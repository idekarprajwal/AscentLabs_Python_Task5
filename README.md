
# Digital Diary 📔

## About the Project
Digital Diary is a Python application that allows users to
write and save personal journal entries with dates.

It stores entries in a text file so they remain available
even after the program closes.

## Features
- Automatically create a dated entry when the program starts.
- Display all previous entries.
- Search entries using keywords.
- View entries by date.
- Edit existing entries.
- Delete unwanted entries.
- Display all dates with saved entries.
- Store data permanently in diary.txt.

## Requirements
- Python 3.x
- No external libraries required.

## How to Run

1. Download or clone this repository.
2. Open the project folder in VS Code or terminal.
3. Run the command:

```bash
python digital_diary.py
```

4. Write your diary entry when prompted.
5. Use the menu to manage your saved entries.

## Sample Output

```text
MY DIGITAL DIARY

Write your diary entry:
> Today I learned Python file handling.
Diary entry saved successfully!

===== DIARY MENU =====
1. View all entries
2. Search by keyword
3. View entries by date
4. Edit an entry
5. Delete an entry
6. List saved dates
7. Exit

Enter your choice: 2
Enter keyword to search: Python

Entry 1
Date: 2026-12-11 10:30:00
Content: Today I learned Python file handling.

Enter your choice: 7
Your diary is saved. Goodbye!
```

## Technologies Used
- Python
- File handling
- JSON
- Datetime module
- Functions
- Lists and dictionaries
- String searching

## Author
Internship Task 5 - Ascent Labs
