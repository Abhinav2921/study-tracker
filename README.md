# Study Tracker

A simple command line program to track your daily study tasks. Add tasks by subject, mark them done, and see what is still pending. Your data is saved in a file, so nothing is lost when you close the program.

Written in plain Python (standard library only) as a beginner project.

## Features

- Add a task with a subject and a description
- Mark a task as complete
- View all pending tasks
- View all completed tasks (your record)
- Data saved automatically in `tasks.json`

## How to run

1. Install Python 3
2. Put `tracker.py` in a folder
3. Open a terminal in that folder and run:

```
python tracker.py
```

A file named `tasks.json` is created the first time you add a task.

## Sample output

```
=== Study Tracker ===
1. Task add karo
2. Task complete karo
3. Pending tasks dekho
4. Completed tasks dekho
5. Exit
Choice (1-5): 3

--- Pending Tasks ---
[1] Python: Loops padhna
[2] MAD: Unit 2 notes

Choice (1-5): 2
Complete karne wale task ka ID: 1
Shabash! Task complete mark ho gaya.

Choice (1-5): 4

--- Completed Tasks ---
[1] Python: Loops padhna  (done)
```

## What I learned

Functions, lists, dictionaries, loops, file handling (JSON), and input/print.

## Ideas to improve

- Add due dates
- Delete a task
- Show a daily summary
