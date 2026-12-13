# My-first-hackathon-project

from flask import Flask, render_template, request, redirect
import sqlite3
from datetime import date

app = Flask(__name__)

def connect_db():
    return sqlite3.connect("attendance.db")

@app.route("/")
def home():
    db = connect_db()
    cursor = db.cursor()

    cursor.execute("""
    CREATE TABLE IF NOT EXISTS students (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        roll TEXT UNIQUE NOT NULL
    )
    """)

    cursor.execute("""
    CREATE TABLE IF NOT EXISTS attendance (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        roll TEXT,
        day TEXT,
        status TEXT
    )
    """)

    cursor.execute("SELECT * FROM students")
    students = cursor.fetchall()

    cursor.execute(
        "SELECT COUNT(*) FROM attendance WHERE day=? AND status='Present'",
        (str(date.today()),)
    )
    present = cursor.fetchone()[0]

    db.close()

    return render_template(
        "index.html",
        students=students,
        present=present
    )

@app.route("/add", methods=["POST"])
def add_student():
    name = request.form["name"]
    roll = request.form["roll"]

    db = connect_db()
    cursor = db.cursor()

    try:
        cursor.execute(
            "INSERT INTO students (name, roll) VALUES (?, ?)",
            (name, roll)
        )
        db.commit()
    except sqlite3.IntegrityError:
        pass

    db.close()
    return redirect("/")

@app.route("/mark/<roll>")
def mark_attendance(roll):
    db = connect_db()
    cursor = db.cursor()
    today = str(date.today())

    cursor.execute(
        "SELECT id FROM attendance WHERE roll=? AND day=?",
        (roll, today)
    )

    if cursor.fetchone() is None:
        cursor.execute(
            "INSERT INTO attendance (roll, day, status) VALUES (?, ?, ?)",
            (roll, today, "Present")
        )
        db.commit()

    db.close()
    return redirect("/")

if __name__ == "__main__":
    app.run(debug=True)
