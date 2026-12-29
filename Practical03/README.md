# Practical 03: Process Text Files Using grep, cut, sort, uniq, wc, Pipes and Redirection

- **Course:** Linux/Unix Shell Scripting Lab (`N-SECIT401P`)
- **Module:** Module II – Text Processing & Data Manipulation Mastery
- **Mapped CO:** CO2
- **Difficulty:** Basic
- **Environment:** Web Terminal Linux (`webterm`), Bash shell

## Aim
To filter, extract, sort, count, and analyse text data using Linux text-processing utilities, pipes, and input/output redirection.

## Prerequisites & Requirements
- Basic file handling and familiarity with the Linux terminal.
- **Software / Tools:** Ubuntu/Web Terminal Linux, Bash shell, and a text editor.

## Theory / Concept
- **`grep` (Pattern Filtering):** Searches input text line by line and prints lines matching a specified pattern (e.g., `grep ',IT,' employees.txt`).
- **`cut` (Field Extraction):** Extracts specific columns/fields from structured text using a delimiter flag (`-d','`) and field selector (`-f2`, `-f2,3`).
- **`sort` & `uniq` (Ordering & Deduplication):** `sort` arranges lines alphabetically or by a chosen key field (`-t',' -k2`). Because `uniq` only detects **adjacent** duplicate lines, sorting first allows `uniq` and `uniq -c` to accurately identify unique entries and count frequencies.
- **`wc` (Word Count):** Reports the number of lines (`-l`), words (`-w`), and bytes/characters (`-c`) in a file.
- **Pipes (`|`) & Redirection (`>`, `>>`, `<<`):** A pipe sends the stdout of one command directly into the stdin of the next. Output redirection writes results to a file (`>` overwrites, `>>` appends), while a here-document (`<<'EOF'`) supplies multi-line inline input.

## Procedure
1. Create the workspace directory `~/NSECIT401P` and subdirectory `Practical03`, then navigate into it.
2. Create the sample employee data file (`employees.txt`) using a `cat` here-document (`<<'EOF'`).
3. Use `grep` to display records belonging to the `IT` department.
4. Use `cut` to extract the employee name column (`-f2`) and both name and department columns (`-f2,3`).
5. Use `sort` with comma delimiter (`-t','`) and key field 2 (`-k2`) to sort records alphabetically by employee name.
6. Combine `cut`, `sort`, and `uniq` (and `uniq -c`) with pipes to list unique departments and count employees per department.
7. Use `wc -l`, `wc -w`, and `wc -c` to count lines, words, and bytes in `employees.txt`.
8. Combine `grep` and `cut` with a pipe and redirect (`>`) the filtered IT employee names into `it_employees.txt`, then inspect the file using `cat`.

## Commands Executed
```bash
mkdir NSECIT401P
cd ~/NSECIT401P
mkdir -p Practical03
cd Practical03
cat > employees.txt <<'EOF'
E101,Asha,IT,45000
E102,Rohan,HR,38000
E103,Meera,IT,52000
E104,Arjun,Sales,41000
E105,Neha,IT,48000
E106,Kabir,HR,39000
E107,Meera,IT,52000
EOF
grep ',IT,' employees.txt
cut -d',' -f2 employees.txt
cut -d',' -f2,3 employees.txt
sort -t',' -k2 employees.txt
cut -d',' -f3 employees.txt | sort | uniq
cut -d',' -f3 employees.txt | sort | uniq -c
wc -l employees.txt
wc -w employees.txt
wc -c employees.txt
grep ',IT,' employees.txt | cut -d',' -f2 > it_employees.txt
cat it_employees.txt
```

## Observation (Command-Wise)

| S. No. | Command Executed | Observation |
| :--- | :--- | :--- |
| 1 | `mkdir NSECIT401P` | Created the main lab directory `NSECIT401P` in the home directory. |
| 2 | `cd ~/NSECIT401P` | Switched into `~/NSECIT401P`. |
| 3 | `mkdir -p Practical03` | Created the dedicated `Practical03` working directory. |
| 4 | `cd Practical03` | Switched into `~/NSECIT401P/Practical03`. |
| 5 | `cat > employees.txt <<'EOF' ... EOF` | Created `employees.txt` with 7 comma-separated employee records (`ID,Name,Department,Salary`). |
| 6 | `grep ',IT,' employees.txt` | Filtered and displayed the 4 records belonging to the `IT` department (`E101`, `E103`, `E105`, `E107`). |
| 7 | `cut -d',' -f2 employees.txt` | Extracted only the 2nd field (employee names) from all 7 records. |
| 8 | `cut -d',' -f2,3 employees.txt` | Extracted both the 2nd (name) and 3rd (department) fields separated by a comma. |
| 9 | `sort -t',' -k2 employees.txt` | Sorted all employee records alphabetically by the 2nd column (name: `Arjun` to `Rohan`). |
| 10 | `cut -d',' -f3 employees.txt \| sort \| uniq` | Listed the 3 unique departments in sorted order: `HR`, `IT`, `Sales`. |
| 11 | `cut -d',' -f3 employees.txt \| sort \| uniq -c` | Displayed department frequencies: `2 HR`, `4 IT`, `1 Sales`. |
| 12 | `wc -l employees.txt` | Counted `7` lines in `employees.txt`. |
| 13 | `wc -w employees.txt` | Counted `7` whitespace-separated words (each comma-separated row counts as one word). |
| 14 | `wc -c employees.txt` | Reported `141` bytes (including newline characters) in `employees.txt`. |
| 15 | `grep ',IT,' employees.txt \| cut -d',' -f2 > it_employees.txt` | Filtered IT records, extracted employee names, and redirected the output into `it_employees.txt`. |
| 16 | `cat it_employees.txt` | Confirmed `it_employees.txt` contains the 4 IT employee names: `Asha`, `Meera`, `Neha`, `Meera`. |

## Terminal Output
```text
user@webterm:~$ mkdir NSECIT401P
user@webterm:~$ cd ~/NSECIT401P
user@webterm:~/NSECIT401P$ mkdir -p Practical03
user@webterm:~/NSECIT401P$ cd Practical03
user@webterm:~/NSECIT401P/Practical03$ cat > employees.txt <<'EOF'
> E101,Asha,IT,45000
> E102,Rohan,HR,38000
> E103,Meera,IT,52000
> E104,Arjun,Sales,41000
> E105,Neha,IT,48000
> E106,Kabir,HR,39000
> E107,Meera,IT,52000
> EOF
user@webterm:~/NSECIT401P/Practical03$ grep ',IT,' employees.txt
E101,Asha,IT,45000
E103,Meera,IT,52000
E105,Neha,IT,48000
E107,Meera,IT,52000
user@webterm:~/NSECIT401P/Practical03$ cut -d',' -f2 employees.txt
Asha
Rohan
Meera
Arjun
Neha
Kabir
Meera
user@webterm:~/NSECIT401P/Practical03$ cut -d',' -f2,3 employees.txt
Asha,IT
Rohan,HR
Meera,IT
Arjun,Sales
Neha,IT
Kabir,HR
Meera,IT
user@webterm:~/NSECIT401P/Practical03$ sort -t',' -k2 employees.txt
E104,Arjun,Sales,41000
E101,Asha,IT,45000
E106,Kabir,HR,39000
E103,Meera,IT,52000
E107,Meera,IT,52000
E105,Neha,IT,48000
E102,Rohan,HR,38000
user@webterm:~/NSECIT401P/Practical03$ cut -d',' -f3 employees.txt | sort | uniq
HR
IT
Sales
user@webterm:~/NSECIT401P/Practical03$ cut -d',' -f3 employees.txt | sort | uniq -c
      2 HR
      4 IT
      1 Sales
user@webterm:~/NSECIT401P/Practical03$ wc -l employees.txt
7 employees.txt
user@webterm:~/NSECIT401P/Practical03$ wc -w employees.txt
7 employees.txt
user@webterm:~/NSECIT401P/Practical03$ wc -c employees.txt
141 employees.txt
user@webterm:~/NSECIT401P/Practical03$ grep ',IT,' employees.txt | cut -d',' -f2 > it_employees.txt
user@webterm:~/NSECIT401P/Practical03$ cat it_employees.txt
Asha
Meera
Neha
Meera
user@webterm:~/NSECIT401P/Practical03$
```

## Environment Note
Executed in a Linux web terminal (`user@webterm`) using the Bash shell. Notice that `wc -w` reports `7` because fields are separated by commas rather than whitespace, so each record is treated as a single word token.

## Output Screenshots
![Practical 03 Output Part 1](./assets/output-1.png)
![Practical 03 Output Part 2](./assets/output-2.png)

## Conclusion
Successfully filtered, extracted, sorted, counted, and analysed structured CSV-like text data using `grep`, `cut`, `sort`, `uniq`, and `wc`, and combined them via pipes (`|`) and output redirection (`>`) to generate a filtered report (`it_employees.txt`).

**CO Mapping Justification:**
- **CO2:** Addressed because students apply text-processing utilities, pipes, filters, and redirection to manipulate and summarise data for administrative tasks.

## Post-Lab Questions

### Q1. What is the purpose of a pipe (`|`)?
A **pipe (`|`)** connects the standard output (`stdout`) of one command directly to the standard input (`stdin`) of the next command, allowing multiple simple utilities to be chained together into a single data-processing pipeline without creating intermediate files (e.g., `grep ',IT,' employees.txt | cut -d',' -f2`).

### Q2. Differentiate between `>` and `>>` redirection.
- **`>` (overwrite redirection):** Writes command output to a file, creating the file if it does not exist or **replacing (truncating)** its existing contents if it already exists.
- **`>>` (append redirection):** Writes command output to the **end** of a file without deleting existing content, creating the file if it does not exist.

### Q3. Why is `sort` commonly used before `uniq`?
Because `uniq` only compares and collapses **adjacent (consecutive)** duplicate lines. If identical values are scattered across a file (like `IT` and `HR` in `employees.txt`), `uniq` alone will not detect them as duplicates. Running `sort` first groups identical lines together so `uniq` and `uniq -c` can reliably deduplicate and count them.

### Q4. What is the purpose of the `-d` option in `cut`?
The `-d` option specifies the **delimiter character** that separates fields on each line (by default, `cut` uses a tab character). For example, `cut -d',' -f2 employees.txt` tells `cut` to split each record on commas (`,`) and extract the second field.

### Q5. How can `grep` be used for case-insensitive searching?
Use the **`-i`** (`--ignore-case`) option with `grep`. For example:
```bash
grep -i ',it,' employees.txt
```
This matches `IT`, `it`, `It`, or `iT` regardless of letter casing.
