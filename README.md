# 🧠 Spaced Repetition Revision Reminder
A simple yet powerful Python script to automate your revision schedule based on the principles of spaced repetition. Never forget what you've learned again!

This script scans a folder of your daily notes, calculates the optimal dates for you to revise them, and reminds you when a file is due for review.

## ✨ Features
* Automated Scheduling: Automatically calculates revision dates at intervals of 1, 3, 7, 15, 30, 60, 120, and 240 days.

* Smart Tracking: Remembers which revisions you've completed so you're never reminded twice.

* Interactive Confirmation: Reminders persist throughout the day until you confirm that you've completed the revision.

* Flexible File Naming: Uses regular expressions to find the date in your filenames, allowing for flexible naming conventions.

* Easy to Customize: Easily change the revision intervals to match your personal learning style.

## ⚙️ How It Works
The script follows a simple, powerful logic every time you run it:

1. 📂 Scan Notes Folder: It reads all the .txt files in your specified notes folder.

2. 📆 Parse Dates: It extracts the creation date from each filename (e.g., from 01-My Notes on AI-21-08-25.txt).

3. 🧠 Calculate Revisions: For each file, it calculates all future revision dates based on the predefined intervals.

4. ✅ Check Against Tracker: It checks a special file, revision_tracker.json, to see which revisions you've already completed.

5. 🔔 Generate Reminders: If a calculated revision date is today AND it hasn't been completed, it adds the file to a reminder list.

6. 🙋‍♂️ Ask for Confirmation: It displays the list of due files and asks for your confirmation before marking them as "done" for the day.

## 🚀 Getting Started
Follow these steps to get the script up and running on your local machine.

1. Prerequisites
Make sure you have Python 3 installed on your system. You can check this by running:

```python 
    python --version
```

2. Setup
    1. Save the Script: Save the Python code into a file named reminder.py.

    2. Configure the Folder Path: Open reminder.py and change the NOTES_FOLDER variable to the full path of the folder where you will store your notes.

    ```
    # ❗ IMPORTANT: Change this path!
    NOTES_FOLDER = "C:\\Users\\YourUser\\Desktop\\MyNotes"
    ```

3. File Naming Convention
For the script to work, your text files must contain a date in `dd-mm-yy` format. The script is smart enough to find it even if there's other text.

✅ Good Examples:

`01-My First Note-21-08-25.txt`

`History Lecture 21-08-25.txt`

`21-08-25-Physics.txt`

❌ Bad Examples:

`My Note.txt` (No date)

`Note from 21st August 2025.txt` (Wrong format)

`21_08_25.txt` (Uses underscores instead of dashes)

4. Running the Script
    1. Open your terminal or command prompt.

    2. Navigate to the directory where you saved reminder.py.

    3. Run the script with the following command:

    ```python
    python reminder.py
    ```

## 📝 Example Workflow
Here’s what you’ll see when you run the script:
```
$ python reminder.py
Checking for revisions due on: 21-Aug-2025

--- Revision Reminder ---
🔔 The following files are due for revision today:

  - 05-History Notes-14-08-25.txt
  - 02-Python Concepts-06-08-25.txt
-------------------------
Mark these as completed for today? (yes/no): yes
-------------------------
✅ Great! Your revision tracker has been updated.
```

If you type `no`, the tracker won't be updated, and you'll see the same reminders the next time you run the script.

## 🔧 Customization
You can easily tailor the spaced repetition schedule to your needs by modifying the REVISION_INTERVALS list at the top of the script.

```
# Feel free to add, remove, or change these numbers (in days).
REVISION_INTERVALS = [1, 3, 7, 15, 30, 60, 120, 240]
```
> [MANAS RANJAN](https://github.com/toadsage01/)