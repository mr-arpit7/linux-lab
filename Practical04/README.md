# Practical 04: Manipulate and Extract Text Data Using sed and awk

- **Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)
- **Module:** Module II – Text Processing & Data Manipulation Mastery
- **Mapped CO:** CO2, CO3
- **Difficulty:** Intermediate
- **Environment:** Web Terminal Linux (`webterm`), Bash shell

## Aim
To perform search, substitution, deletion, field processing, pattern scanning, and report generation using `sed` and `awk`.

## Prerequisites & Requirements
- Completion of Practical 3 and basic understanding of text files and comma-separated fields.
- **Software / Tools:** Ubuntu/Web Terminal Linux, Bash shell, `sed`, `awk`, and a text editor.

## Theory / Concept
- **`sed` (Stream Editor):** Processes input line by line without modifying the source file by default (unless `-i` is used). It excels at filtering lines (`sed -n '/pattern/p'`), substituting text (`sed 's/old/new/g'`), and deleting matching lines (`sed '/pattern/d'`).
- **`sed -n` & Print Flag (`p`):** By default, `sed` prints every line of input after processing. Passing `-n` suppresses automatic output so that only lines explicitly printed (e.g., with `/ERROR/p`) appear.
- **`awk` (Pattern Scanning & Processing Language):** Automatically splits each input record into numbered fields (`$1`, `$2`, ..., `$NF`). The `-F','` option sets the field separator to a comma for CSV processing.
- **Built-in Variable `NR` & `END` Block:** `NR` tracks the current record (line) number, making `NR>1` useful for skipping CSV header rows. Statements inside the `END { ... }` block run once after all input lines are processed, which is ideal for computing totals, counts, and averages.
- **Command Grouping (`{ ... }`):** Multiple shell commands can be grouped so their combined output is redirected once into a file (`> it_report.txt`). In Bash, commands inside `{ ... }` **must** be separated by newlines or semicolons (`;`), with a semicolon/newline before the closing `}`.

## Procedure
1. Navigate to `~/NSECIT401P`, create the dedicated directory `Practical04`, and switch into it.
2. Create the sample log file (`server.log`) and CSV marks file (`marks.csv`) using `cat` here-documents (`<<'EOF'`).
3. Use `sed -n '/ERROR/p'` to display only `ERROR` lines from `server.log`.
4. Use `sed 's/INFO/INFORMATION/g'` to substitute `INFO` with `INFORMATION` in the displayed output.
5. Use `sed '/WARNING/d'` to omit `WARNING` lines from the displayed output.
6. Use `awk -F','` with `NR>1` to print the `Name` (`$2`) and `Marks` (`$4`) columns from `marks.csv`, skipping the header row.
7. Add the condition `$3=="IT"` in `awk` to filter and display only IT department records.
8. Calculate and print the average marks using an `awk` accumulator (`sum += $4; count++`) and an `END` block.
9. Count the number of `ERROR` entries in `server.log` using `awk`.
10. Group `echo` and `awk` inside `{ ... }` (properly separated by newlines) and redirect the output into `it_report.txt`, then inspect it with `cat it_report.txt`.
11. Inspect `server.log` using `cat server.log` to confirm that the original source file remains unmodified.

## Commands Executed
```bash
cd ~/NSECIT401P
mkdir -p Practical04
cd Practical04
cat > server.log <<'EOF'
2026-12-01 INFO Login successful for user1
2026-12-01 ERROR Disk space low on serverA
2026-12-02 INFO Backup completed
2026-12-02 WARNING High memory usage
2026-12-03 ERROR Application failed to start
EOF
cat > marks.csv <<'EOF'
Roll,Name,Department,Marks
1,Asha,IT,82
2,Rohan,HR,68
3,Meera,IT,91
4,Arjun,Sales,74
5,Neha,IT,56
EOF
sed -n '/ERROR/p' server.log
sed 's/INFO/INFORMATION/g' server.log
sed '/WARNING/d' server.log
awk -F',' 'NR>1 {print $2, $4}' marks.csv
awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv
awk -F',' 'NR>1 {sum += $4; count++} END {
  if (count > 0) print "Average marks:", sum/count
}' marks.csv
awk '/ERROR/ {count++} END {print "Error count:", count}' server.log
{
  echo "IT Department Marks Report"
  awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv
} > it_report.txt
cat it_report.txt
cat server.log
```

## Observation (Command-Wise)

| S. No. | Command Executed | Observation |
| :--- | :--- | :--- |
| 1 | `cd ~/NSECIT401P && mkdir -p Practical04 && cd Practical04` | Created and moved into the dedicated `Practical04` working directory. |
| 2 | `cat > server.log <<'EOF' ... EOF` | Created `server.log` with 5 log entries (`2 INFO`, `1 WARNING`, `2 ERROR`). |
| 3 | `cat > marks.csv <<'EOF' ... EOF` | Created `marks.csv` with a header row and 5 student records across `IT`, `HR`, and `Sales`. |
| 4 | `sed -n '/ERROR/p' server.log` | Suppressed default output with `-n` and printed only the 2 `ERROR` lines. |
| 5 | `sed 's/INFO/INFORMATION/g' server.log` | Replaced `INFO` with `INFORMATION` in all matching lines of the displayed output without altering `server.log`. |
| 6 | `sed '/WARNING/d' server.log` | Excluded the `WARNING` entry from the displayed output, showing the remaining 4 lines. |
| 7 | `awk -F',' 'NR>1 {print $2, $4}' marks.csv` | Skipped the header row (`NR>1`) and extracted the `Name` and `Marks` fields for all 5 students. |
| 8 | `awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv` | Filtered and displayed only the 3 IT department records (`Asha 82`, `Meera 91`, `Neha 56`). |
| 9 | `awk -F',' 'NR>1 {sum += $4; count++} END { if (count > 0) print "Average marks:", sum/count }' marks.csv` | Calculated and printed `Average marks: 74.2` (`(82 + 68 + 91 + 74 + 56) / 5`). |
| 10 | `awk '/ERROR/ {count++} END {print "Error count:", count}' server.log` | Scanned `server.log` and reported `Error count: 2`. |
| 11 | `{ echo "IT Department Marks Report"; awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv; } > it_report.txt` | Grouped the report title and filtered IT records into a single output file `it_report.txt`. |
| 12 | `cat it_report.txt` | Confirmed `it_report.txt` contains the heading followed by `Asha 82`, `Meera 91`, and `Neha 56`. |
| 13 | `cat server.log` | Confirmed the original `server.log` still contains unmodified `INFO` and `WARNING` entries. |

> **Correction Note:** In the initial terminal attempt, the report command was entered on a single line without semicolons or newlines:
> ```bash
> { echo "IT Department Marks Report" awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv } > it_report.txt cat it_report.txt
> ```
> Because Bash requires `;` or a newline between commands inside `{ ... }` (and before `}`), it waited for a closing brace on the `>` continuation prompt until interrupted with `Ctrl+C`, leaving `it_report.txt` uncreated. Formatting the group across multiple lines (or separating commands with `;`) resolves the issue.

## Terminal Output
```text
user@webterm:~$ cd ~/NSECIT401P
user@webterm:~/NSECIT401P$ mkdir -p Practical04
user@webterm:~/NSECIT401P$ cd Practical04
user@webterm:~/NSECIT401P/Practical04$ cat > server.log <<'EOF'
> 2026-12-01 INFO Login successful for user1
> 2026-12-01 ERROR Disk space low on serverA
> 2026-12-02 INFO Backup completed
> 2026-12-02 WARNING High memory usage
> 2026-12-03 ERROR Application failed to start
> EOF
user@webterm:~/NSECIT401P/Practical04$ cat > marks.csv <<'EOF'
> Roll,Name,Department,Marks
> 1,Asha,IT,82
> 2,Rohan,HR,68
> 3,Meera,IT,91
> 4,Arjun,Sales,74
> 5,Neha,IT,56
> EOF
user@webterm:~/NSECIT401P/Practical04$ sed -n '/ERROR/p' server.log
2026-12-01 ERROR Disk space low on serverA
2026-12-03 ERROR Application failed to start
user@webterm:~/NSECIT401P/Practical04$ sed 's/INFO/INFORMATION/g' server.log
2026-12-01 INFORMATION Login successful for user1
2026-12-01 ERROR Disk space low on serverA
2026-12-02 INFORMATION Backup completed
2026-12-02 WARNING High memory usage
2026-12-03 ERROR Application failed to start
user@webterm:~/NSECIT401P/Practical04$ sed '/WARNING/d' server.log
2026-12-01 INFO Login successful for user1
2026-12-01 ERROR Disk space low on serverA
2026-12-02 INFO Backup completed
2026-12-03 ERROR Application failed to start
user@webterm:~/NSECIT401P/Practical04$ awk -F',' 'NR>1 {print $2, $4}' marks.csv
Asha 82
Rohan 68
Meera 91
Arjun 74
Neha 56
user@webterm:~/NSECIT401P/Practical04$ awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv
Asha 82
Meera 91
Neha 56
user@webterm:~/NSECIT401P/Practical04$ awk -F',' 'NR>1 {sum += $4; count++} END {
>   if (count > 0) print "Average marks:", sum/count
> }' marks.csv
Average marks: 74.2
user@webterm:~/NSECIT401P/Practical04$ awk '/ERROR/ {count++} END {print "Error count:", count}' server.log
Error count: 2
user@webterm:~/NSECIT401P/Practical04$ {
>   echo "IT Department Marks Report"
>   awk -F',' 'NR>1 && $3=="IT" {print $2, $4}' marks.csv
> } > it_report.txt
user@webterm:~/NSECIT401P/Practical04$ cat it_report.txt
IT Department Marks Report
Asha 82
Meera 91
Neha 56
user@webterm:~/NSECIT401P/Practical04$ cat server.log
2026-12-01 INFO Login successful for user1
2026-12-01 ERROR Disk space low on serverA
2026-12-02 INFO Backup completed
2026-12-02 WARNING High memory usage
2026-12-03 ERROR Application failed to start
user@webterm:~/NSECIT401P/Practical04$
```

## Environment Note
Executed in a Linux web terminal (`user@webterm`) using the Bash shell. Because `sed` was run without the `-i` (in-place) option, `server.log` stayed intact after substitution and deletion commands.

## Output Screenshots
![Practical 04 Output Part 1](./assets/output-1.png)
![Practical 04 Output Part 2](./assets/output-2.png)

## Conclusion
Successfully used `sed` for stream filtering, text substitution, and line deletion, and used `awk` for delimiter-based field extraction, conditional pattern matching, arithmetic aggregation (average marks `74.2`), error counting (`2`), and generating a structured report (`it_report.txt`) without altering the original source files.

**CO Mapping Justification:**
- **CO2:** Addressed by applying text-processing and data-extraction utilities (`sed` and `awk`) to manipulate log and CSV data.
- **CO3:** Addressed by analysing input patterns and combining processing logic with command grouping and redirection to produce a structured report.

## Post-Lab Questions

### Q1. What is the difference between `sed` and `awk`?
- **`sed` (Stream Editor):** Primarily designed for line-oriented text transformations such as search, substitution (`s/old/new/g`), insertion, and deletion (`d`).
- **`awk`:** A full pattern-scanning and data-processing language built for structured, field-based manipulation (`$1`, `$2`, ...), arithmetic calculations, conditionals, loops, and formatted report generation.

### Q2. What does `-F','` specify in `awk`?
The `-F` option sets the **input field separator (`FS`)**. Passing `-F','` tells `awk` to split each line at commas (`,`) instead of the default whitespace, allowing accurate column extraction from CSV files like `marks.csv`.

### Q3. What is the purpose of `NR` in `awk`?
`NR` stands for **Number of Records** and holds the current line/record number processed so far (starting from `1`). It is commonly used to skip header rows (e.g., `NR>1`) or display line numbers.

### Q4. How does `sed -n` differ from `sed` without `-n`?
- Without `-n`, `sed` **automatically prints every line** of the input after applying any editing commands (so `sed '/ERROR/p'` prints non-matching lines once and matching lines twice).
- With `-n` (quiet/silent mode), `sed` **suppresses automatic printing**, outputting only the lines explicitly requested with the `p` command (e.g., `sed -n '/ERROR/p' server.log`).

### Q5. Write an `awk` expression to display records where marks are greater than 75.
```bash
awk -F',' 'NR>1 && $4>75' marks.csv
```
For the sample `marks.csv`, this outputs:
```text
1,Asha,IT,82
3,Meera,IT,91
```
