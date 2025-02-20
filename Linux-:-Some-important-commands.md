# Command Definitions with Examples

## `awk`
**Definition**: A text processing tool for pattern scanning and data extraction from files or input streams.  
**Example**: Print the second column of a file:
```bash
awk '{print $2}' file.txt
```

---

## `sed`
**Definition**: A stream editor used for finding, replacing, and transforming text in files or input streams.  
**Example**: Replace "foo" with "bar" in a file:
```bash
sed 's/foo/bar/g' file.txt
```

---

## `grep`
**Definition**: A command-line tool for searching text or patterns in files or input streams.  
**Example**: Find lines containing "error":
```bash
grep 'error' file.txt
```

---

## `cat`
**Definition**: A command to concatenate and display the content of files.  
**Example**: Display the content of a file:
```bash
cat file.txt
```

---

## `touch`
**Definition**: Creates an empty file or updates the timestamp of an existing file.  
**Example**: Create a new file:
```bash
touch newfile.txt
```

---

## `mkdir -p`
**Definition**: Creates a directory, including parent directories if they don’t exist.  
**Example**: Create nested directories:
```bash
mkdir -p parent/child/grandchild
```

---

## `cp -r`
**Definition**: Copies directories and their contents recursively.  
**Example**: Copy a directory and its contents:
```bash
cp -r source_dir target_dir
```
```

Use rm -r if you want to ensure safe deletion with prompts for write-protected files.
Use rm -rf for fast and unconditional deletion, but be cautious, especially as root, to avoid accidental removal of important files.

```

## **`df -kh`**
**Description**: Shows disk space in a human-readable format, with sizes in KB, MB, or GB.

**Example**:
```bash
df -kh
```
**Output**:
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1       20G   8G   12G  40%  /
```

---

## **`df -sh`**
**Description**: Displays the disk usage summary for a directory in a human-readable format.

**Example**:
```bash
df -sh /home
```
**Output**:
```
10G    /home
```

# `awk` Command Applications

`awk` is a versatile tool for text processing and pattern scanning, commonly used for analyzing and manipulating data from text files. Below are various practical applications of `awk`.

---

## 1. **Print Specific Columns**
**Use Case**: Extract specific columns from a file.

**Example**: Print the second column of a file.
```bash
awk '{ print $2 }' file.txt
```
- `$1`, `$2`, `$3` refer to the first, second, third columns, etc.

---

## 2. **Filter Rows Based on a Condition**
**Use Case**: Print lines that match a specific condition.

**Example**: Print lines where the second column value is greater than 10.
```bash
awk '$2 > 10' file.txt
```
- You can use relational operators (`>`, `<`, `==`, `!=`) to filter rows based on column values.

---

## 3. **Perform Calculations**
**Use Case**: Perform mathematical calculations across columns.

**Example**: Calculate the sum of the values in the third column.
```bash
awk '{ sum += $3 } END { print sum }' file.txt
```
- The `END` block is used to process the results after reading all lines.

---

## 4. **Format and Print Output**
**Use Case**: Format the output to print customized information.

**Example**: Print the first and second columns with custom formatting.
```bash
awk '{ print "Name:", $1, "Age:", $2 }' file.txt
```
- You can concatenate strings with column values for formatted output.

---

## 5. **Using Field Separators**
**Use Case**: Specify a different separator (e.g., CSV or tab-separated values).

**Example**: Use a comma as the field separator for a CSV file.
```bash
awk -F',' '{ print $1, $2 }' file.csv
```
- The `-F` option sets the field separator, such as a comma (`-F','`).

---

## 6. **Pattern Matching**
**Use Case**: Match and process lines that contain a specific pattern.

**Example**: Print lines where the first column equals "apple".
```bash
awk '$1 == "apple"' file.txt
```
- This filters lines that meet the condition (e.g., first column equals "apple").

---

## 7. **Count Occurrences**
**Use Case**: Count occurrences of a specific pattern or column value.

**Example**: Count how many times the value "apple" appears in the first column.
```bash
awk '$1 == "apple" { count++ } END { print count }' file.txt
```
- The variable `count` is incremented for each matching line, and then printed after processing all lines.

---

## 8. **Sum Values in Multiple Columns**
**Use Case**: Sum values from multiple columns.

**Example**: Sum the values from the second and third columns.
```bash
awk '{ sum += $2 + $3 } END { print sum }' file.txt
```
- This adds up the values in the second and third columns across all rows.

---

## 9. **Print Lines Matching a Pattern**
**Use Case**: Print all lines containing a specific pattern.

**Example**: Print lines that contain the word "error".
```bash
awk '/error/' file.txt
```
- Regular expressions are supported, allowing for pattern matching.

---

## 10. **Print Line Numbers**
**Use Case**: Print line numbers along with the text.

**Example**: Print the line number and text for each line.
```bash
awk '{ print NR, $0 }' file.txt
```
- `NR` is a built-in variable that tracks the line number.

---

## 11. **Average Values**
**Use Case**: Compute the average of values in a column.

**Example**: Calculate the average of the third column.
```bash
awk '{ sum += $3; count++ } END { print sum / count }' file.txt
```
- The `END` block computes the average after processing all lines.

---

## 12. **Multiple Conditions**
**Use Case**: Use multiple conditions to filter data.

**Example**: Print lines where the first column is "apple" and the second column is greater than 10.
```bash
awk '$1 == "apple" && $2 > 10' file.txt
```
- Logical operators (`&&`, `||`, `!`) can be used to combine conditions.

---

## 13. **Substitute Text**
**Use Case**: Perform text substitutions on data.

**Example**: Replace all instances of "apple" with "orange" in the file.
```bash
awk '{ gsub("apple", "orange"); print }' file.txt
```
- `gsub` is used to globally substitute all occurrences of a string.

---

## Conclusion
`awk` is a powerful text processing tool with applications ranging from simple column extraction to complex data manipulation, making it essential for system administrators, data analysts, and anyone working with structured text data.

```
