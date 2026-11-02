# Student Management System

A command-line app for keeping track of student marks. You can create a list of students, save it as a CSV file, add, search, update, and delete students, look at statistics, make a few charts, sort and filter the list, and export it to Excel or as a PDF report.

I built it step by step while learning Python. It's still being improved, and the known issues are listed below.

## Features

- Create, open, and save student lists as CSV files
- Add, view, search, update, and delete students
- Overall statistics: average, highest, lowest, and total students
- Subject statistics for any subject you pick
- Charts: a bar chart of marks, a pie chart of grades, and a marks histogram
- Sort by name, marks, or roll number, or show only passed or failed students
- Export the list to an Excel file or a PDF report

## How grades work

Grades are calculated automatically from the marks when a student is added or updated.

| Marks | Grade |
|---|---|
| 90 and above | A+ |
| 80 to 89 | A |
| 70 to 79 | B |
| 60 to 69 | C |
| 50 to 59 | D |
| Below 50 | Fail |

Anything below 50 counts as a fail. The passing mark is set in `config.py`.

## Project structure

- `main.py` is the program you run. It contains the menu and most of the logic.
- `student.py` has the `Student` class and the `StudentManager` class that keeps the list in memory.
- `config.py` holds the CSV column names and the passing mark.
- `excel_export.py` writes the current list to an Excel file.
- `student_gui.py` is an early start on a graphical version. See the GUI section below.
- `student.csv`, `cse1.csv`, `pk.csv`, `eshmeet.csv`, and similar files are sample or test lists.
- `cse1_report.pdf`, `student_report.pdf`, `student_report.xlsx`, and `cse1.xlsx` are example exports.
- `test.py` is a scratch file that just prints a line.

## Requirements

You need Python 3 and these packages:

```
pip install pandas numpy matplotlib openpyxl reportlab
```

The GUI also needs `customtkinter`, which you only need if you want to run `student_gui.py`.

## Running it

Run the program from the folder where you want your student lists to live:

```
python main.py
```

The app saves and opens CSV files in the folder you run it from, so the location matters. Option 2 lists every `.csv` file in that folder, so any scratch CSV files you have there will show up too.

## Menu

| Option | What it does |
|---|---|
| 1 | Create a new empty student list. You give it a name, and it saves `<name>.csv`. |
| 2 | Open an existing list from the current folder. |
| 3 | Add a student. You enter the name, roll number, subject, and marks. The roll number has to be unique. |
| 4 | View every student in the current list. |
| 5 | Search for a student by roll number. |
| 6 | Update a student. You enter the name, subject, and marks again. |
| 7 | Delete a student by roll number. |
| 8 | Show overall statistics: average, highest, lowest, and total students. |
| 9 | Show statistics for one subject. |
| 10 | Draw a graph: bar chart of marks, pie chart of grades, or a marks histogram. |
| 11 | Sort the list by name, marks, or roll number, or show passed or failed students. |
| 12 | Export the current list to Excel. |
| 13 | Export a PDF report. |
| 14 | Exit. |

Marks have to be whole numbers from 0 to 100.

## List format

Every list is a CSV file with exactly these columns, in this order:

```
rollno,name,subject,marks,grade
1,ana,python,90,A+
2,krn,python,45,Fail
```

When you open a file, the program checks that the column names match. If they don't, it refuses to open the file.

## Exports

Option 12 writes an Excel file with the same name as the list, for example `cse1.xlsx`. The sheet has a styled header row and columns for name, roll number, subject, marks, and grade.

Option 13 writes a PDF named after the list, for example `cse1_report.pdf`. The report has a summary (total students, average, highest and lowest marks, and how many passed and failed), the top performer, and a table of every student.

## Graphs

Option 10 opens the chart in its own window. Close the window to get back to the menu.

## GUI (work in progress)

`student_gui.py` is a start on a graphical version built with `customtkinter`. Right now only the Add Student screen does anything, and it appends a row to `student.csv` with name, roll number, and marks. That layout doesn't match the CLI's format, so the GUI isn't connected to the rest of the project yet. The other sidebar buttons don't do anything yet.

## Known issues

- Statistics, graphs, sorting, and exports work from an in-memory copy of the list. After you delete a student, they can still show up in those features until you reopen the list. Updating a student has the same problem.
- Roll numbers are compared as text when you add a student, but as numbers after you reopen a file. Because of this, you can add a duplicate roll number to a list you've reopened.
- Opening a list prints a `DEBUG:` line with the full list. It's left over from testing.
- The repo has some leftover scratch files from testing (`test.py`, `dd.csv`, `hii.csv`, `dia.csv.csv`, and others).

## Next steps

- Fix the issues above
- Finish the GUI so it works with the same CSV format as the CLI
- Move away from pandas and numpy toward Python's standard library, using `csv` and `statistics`
- Remove the scratch files
