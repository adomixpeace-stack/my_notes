# Write three notes to a new file
with open("my_notes.txt", "w") as f:
    f.write("Python is fun\n")
    f.write("Files are useful\n")
    f.write("Week 7 is going well\n")

# Add a fourth note WITHOUT erasing the first three
with open("my_notes.txt", "a") as f:
    f.write("I added this later\n")

# Read the file back and print each line with no blank lines between
print("--- My notes ---")
with open("my_notes.txt", "r") as f:
    for line in f:
        print(line.strip())

# Count the lines
with open("my_notes.txt", "r") as f:
    lines = f.readlines()
print("Total lines:", len(lines))
name,hub,score
Amina,ASAL,82
Brian,NENAP,45
Fatuma,ASAL,90
Kevin,TCDM,61
Halima,NENAP,38
import csv

try:
    with open("hubs.csv", "r") as f:
        rows = list(csv.DictReader(f))
except FileNotFoundError:
    print("hubs.csv not found")
    rows = []

total = 0
passed = 0

for row in rows:
    score = int(row["score"])
    total += score
    if score >= 50:
        passed += 1

failed = len(rows) - passed
average = round(total / len(rows), 1) if rows else 0

with open("report.txt", "w") as f:
    f.write("LEARNER REPORT\n")
    f.write("Total learners: " + str(len(rows)) + "\n")
    f.write("Passed: " + str(passed) + "\n")
    f.write("Failed: " + str(failed) + "\n")
    f.write("Average score: " + str(average) + "\n")

print("Report written to report.txt")
LEARNER REPORT
Total learners: 5
Passed: 3
Failed: 2
Average score: 63.2
# Week 7 Assignment: My Notes & The Report Builder

- `my_notes.py`: Writes, appends, reads, and counts lines in a text file.
- `my_notes.txt`: Generated text file storing the four saved notes.
- `report_builder.py`: Reads learner data from `hubs.csv`, handles missing files safely, and writes a summary report.
- `hubs.csv`: CSV dataset containing learner names, hubs, and test scores.
- `report.txt`: Generated summary report with total learners, pass/fail counts, and average score.
- `README.md`: Overview of the repository files and file-mode behavior.

## What would happen if `"a"` were changed to `"w"` in Question 1?
Changing `"a"` (append mode) to `"w"` (write mode) would erase the existing contents of `my_notes.txt` before writing the fourth note. Instead of having 4 lines, `my_notes.txt` would be overwritten to contain only `"I added this later"` (1 line).
