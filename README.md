"""
Student Record Management System
Module 02: Functions, Files & Exception Handling

Features:
- CRUD operations (Create, Read, Update, Delete)
- Persistent storage in JSON and CSV
- Functions with parameters / return values / default args
- Lambda functions and list comprehensions
- Exception handling with try-except-else-finally
"""

import csv
import json
import os

JSON_FILE = "students.json"
CSV_FILE = "students.csv"
FIELDS = ["id", "name", "age", "course", "marks"]


# ---------------------------------------------------------------- Storage
def load_students(filename=JSON_FILE):
    """Load students from a JSON file. Returns [] if file is missing/corrupt."""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return []
    except json.JSONDecodeError:
        print("Warning: JSON file is corrupted. Starting with empty records.")
        return []


def save_students(students, filename=JSON_FILE):
    """Save students to JSON and mirror to CSV."""
    try:
        with open(filename, "w", encoding="utf-8") as f:
            json.dump(students, f, indent=4)
        export_csv(students)
    except OSError as e:
        print(f"Error saving data: {e}")


def export_csv(students, filename=CSV_FILE):
    with open(filename, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=FIELDS)
        writer.writeheader()
        writer.writerows(students)


def import_csv(filename=CSV_FILE):
    """Read students from CSV, converting numeric fields."""
    students = []
    try:
        with open(filename, newline="", encoding="utf-8") as f:
            for row in csv.DictReader(f):
                row["id"] = int(row["id"])
                row["age"] = int(row["age"])
                row["marks"] = float(row["marks"])
                students.append(row)
    except FileNotFoundError:
        print(f"{filename} not found.")
    except (ValueError, KeyError) as e:
        print(f"Invalid CSV data: {e}")
    return students


# ---------------------------------------------------------------- Helpers
def next_id(students):
    return max((s["id"] for s in students), default=0) + 1


def find_student(students, student_id):
    return next((s for s in students if s["id"] == student_id), None)


def read_int(prompt, min_val=None, max_val=None):
    """Keep asking until a valid integer is entered."""
    while True:
        try:
            value = int(input(prompt))
        except ValueError:
            print("Please enter a valid whole number.")
            continue
        if (min_val is not None and value < min_val) or (
            max_val is not None and value > max_val
        ):
            print(f"Value must be between {min_val} and {max_val}.")
            continue
        return value


def read_float(prompt, min_val=0, max_val=100):
    while True:
        try:
            value = float(input(prompt))
            if min_val <= value <= max_val:
                return value
            print(f"Value must be between {min_val} and {max_val}.")
        except ValueError:
            print("Please enter a valid number.")


def read_text(prompt):
    while True:
        value = input(prompt).strip()
        if value:
            return value
        print("This field cannot be empty.")


def grade(marks):
    """Return grade for marks."""
    if marks >= 90:
        return "A+"
    if marks >= 75:
        return "A"
    if marks >= 60:
        return "B"
    if marks >= 40:
        return "C"
    return "F"


def print_table(students):
    if not students:
        print("No records found.")
        return
    print(f"\n{'ID':<5}{'Name':<22}{'Age':<6}{'Course':<18}{'Marks':<8}Grade")
    print("-" * 66)
    for s in students:
        print(
            f"{s['id']:<5}{s['name']:<22}{s['age']:<6}"
            f"{s['course']:<18}{s['marks']:<8}{grade(s['marks'])}"
        )


# ------------------------------------------------------------------ CRUD
def add_student(students):
    student = {
        "id": next_id(students),
        "name": read_text("Name: "),
        "age": read_int("Age (5-100): ", 5, 100),
        "course": read_text("Course: "),
        "marks": read_float("Marks (0-100): "),
    }
    students.append(student)
    save_students(students)
    print(f"Student added with ID {student['id']}.")


def view_students(students):
    print_table(students)


def search_students(students):
    keyword = input("Search by name/course: ").strip().lower()
    # list comprehension
    results = [
        s for s in students
        if keyword in s["name"].lower() or keyword in s["course"].lower()
    ]
    print_table(results)


def update_student(students):
    try:
        student = find_student(students, read_int("Enter student ID to update: "))
        if student is None:
            raise LookupError("Student not found.")
    except LookupError as e:
        print(e)
        return

    print("Leave blank to keep the current value.")
    name = input(f"Name [{student['name']}]: ").strip()
    course = input(f"Course [{student['course']}]: ").strip()
    age = input(f"Age [{student['age']}]: ").strip()
    marks = input(f"Marks [{student['marks']}]: ").strip()

    try:
        if name:
            student["name"] = name
        if course:
            student["course"] = course
        if age:
            student["age"] = int(age)
        if marks:
            m = float(marks)
            if not 0 <= m <= 100:
                raise ValueError("Marks must be between 0 and 100.")
            student["marks"] = m
    except ValueError as e:
        print(f"Invalid input, some changes may not apply: {e}")
    else:
        print("Student updated.")
    finally:
        save_students(students)  # always persist


def delete_student(students):
    student = find_student(students, read_int("Enter student ID to delete: "))
    if student is None:
        print("Student not found.")
        return
    if input(f"Delete {student['name']}? (y/n): ").lower() == "y":
        students.remove(student)
        save_students(students)
        print("Student deleted.")


# ------------------------------------------------------------- Analytics
def show_statistics(students):
    if not students:
        print("No data available.")
        return
    marks = [s["marks"] for s in students]  # list comprehension
    topper = max(students, key=lambda s: s["marks"])  # lambda
    print(f"\nTotal students : {len(students)}")
    print(f"Average marks  : {sum(marks) / len(marks):.2f}")
    print(f"Highest marks  : {max(marks)} ({topper['name']})")
    print(f"Lowest marks   : {min(marks)}")
    print(f"Passed (>=40)  : {len([m for m in marks if m >= 40])}")


def sort_students(students):
    print("1. By name  2. By marks (high to low)  3. By age")
    choice = read_int("Choice: ", 1, 3)
    keys = {
        1: lambda s: s["name"].lower(),
        2: lambda s: -s["marks"],
        3: lambda s: s["age"],
    }
    print_table(sorted(students, key=keys[choice]))


def import_from_csv(students):
    imported = import_csv()
    if imported:
        students[:] = imported
        save_students(students)
        print(f"Imported {len(imported)} records.")


# ------------------------------------------------------------------ Menu
def menu():
    print(
        """
===== Student Record Management System =====
1. Add student
2. View all students
3. Search students
4. Update student
5. Delete student
6. Sort students
7. Statistics
8. Import from CSV
9. Exit"""
    )


def main():
    students = load_students()
    actions = {
        1: add_student,
        2: view_students,
        3: search_students,
        4: update_student,
        5: delete_student,
        6: sort_students,
        7: show_statistics,
        8: import_from_csv,
    }
    while True:
        menu()
        try:
            choice = read_int("Enter choice: ", 1, 9)
            if choice == 9:
                print("Goodbye!")
                break
            actions[choice](students)
        except (KeyboardInterrupt, EOFError):
            print("\nExiting.")
            break
        except Exception as e:  # last-resort safety net
            print(f"Unexpected error: {e}")


if __name__ == "__main__":
    main()
