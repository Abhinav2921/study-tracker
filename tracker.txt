# Study Tracker - daily study task tracker (command line)
# Sirf Python standard library use hui hai.

import json
import os

FILE_NAME = "tasks.json"  # saara data is file mein save hoga


def load_tasks():
    # Agar file hai to data padho, nahi to khali list do
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as f:
            return json.load(f)
    return []


def save_tasks(tasks):
    # List ko file mein likh do taaki band karne par bhi data bache
    with open(FILE_NAME, "w") as f:
        json.dump(tasks, f, indent=2)


def add_task(tasks):
    subject = input("Subject (e.g. Python): ").strip()
    title = input("Kya karna hai: ").strip()
    if subject == "" or title == "":
        print("Subject aur task khali nahi ho sakte.")
        return
    # Naya ID = purane tasks ki sankhya + 1 (max ID se, taaki repeat na ho)
    new_id = max([t["id"] for t in tasks], default=0) + 1
    tasks.append({"id": new_id, "subject": subject, "title": title, "done": False})
    save_tasks(tasks)
    print("Task add ho gaya! (ID:", new_id, ")")


def show_pending(tasks):
    print("\n--- Pending Tasks ---")
    found = False
    for t in tasks:
        if not t["done"]:
            print(f"[{t['id']}] {t['subject']}: {t['title']}")
            found = True
    if not found:
        print("Koi pending task nahi. Great job!")


def show_completed(tasks):
    print("\n--- Completed Tasks ---")
    found = False
    for t in tasks:
        if t["done"]:
            print(f"[{t['id']}] {t['subject']}: {t['title']}  (done)")
            found = True
    if not found:
        print("Abhi koi task complete nahi hua.")


def complete_task(tasks):
    show_pending(tasks)
    try:
        task_id = int(input("Complete karne wale task ka ID: "))
    except ValueError:
        print("Sahi number daalo.")
        return
    for t in tasks:
        if t["id"] == task_id:
            if t["done"]:
                print("Ye task pehle se complete hai.")
            else:
                t["done"] = True
                save_tasks(tasks)
                print("Shabash! Task complete mark ho gaya.")
            return
    print("Is ID ka koi task nahi mila.")


def main():
    tasks = load_tasks()
    while True:
        print("\n=== Study Tracker ===")
        print("1. Task add karo")
        print("2. Task complete karo")
        print("3. Pending tasks dekho")
        print("4. Completed tasks dekho")
        print("5. Exit")
        choice = input("Choice (1-5): ").strip()
        if choice == "1":
            add_task(tasks)
        elif choice == "2":
            complete_task(tasks)
        elif choice == "3":
            show_pending(tasks)
        elif choice == "4":
            show_completed(tasks)
        elif choice == "5":
            print("Bye! Kal phir padhai karenge.")
            break
        else:
            print("Galat choice, 1 se 5 ke beech chuno.")


main()
