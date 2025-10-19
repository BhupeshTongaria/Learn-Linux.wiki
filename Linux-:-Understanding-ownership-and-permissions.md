🗂️ File Details [ -rwxr-xr-x 1 azureuser azureuser 723 Oct 19 17:14 usergroupadd.sh ]


| Field | Meaning |
|--------|----------|
| `-rwxr-xr-x` | **Permissions:** Regular file (`-`), owner can read/write/execute, group and others can read/execute |
| `1` | **Hard Link Count:** Number of hard links to the file |
| `azureuser` | **Owner:** The user who owns the file |
| `azureuser` | **Group:** The group that owns the file |
| `723` | **Size:** File size in bytes |
| `Oct 19 17:14` | **Last Modified:** Date and time of last modification |
| `usergroupadd.sh` | **Filename:** Name of the file |

---

## 🔐 Permissions Breakdown (`-rwxr-xr-x`)

| Section | Symbol | Meaning |
|----------|---------|----------|
| File type | `-` | Regular file (not a directory) |
| Owner (User) | `rwx` | Read, write, and execute permissions |
| Group | `r-x` | Read and execute permissions |
| Others | `r-x` | Read and execute permissions |

> **Summary:**  
> The file `usergroupadd.sh` is a **shell script** owned by the user and group `azureuser`.  
> It is **executable by everyone**, but **only the owner can modify it**.

---

## 📜 Common Permission Patterns

| Permission String | File Type | Owner | Group | Others | Explanation |
|--------------------|------------|---------|----------|----------|-------------|
| `-rwxr-xr-x` | Regular file | Read, Write, Execute | Read, Execute | Read, Execute | Owner can read/write/execute; group and others can read/execute |
| `-rw-r--r--` | Regular file | Read, Write | Read | Read | Owner can read/write; group and others can only read |
| `drwxr-xr-x` | Directory | Read, Write, Execute | Read, Execute | Read, Execute | Owner can manage contents; group and others can list and access files |

---

## 🧩 Symbol Meanings

| Symbol | Meaning |
|---------|----------|
| `d` | Directory |
| `-` | Regular file |
| `r` | Read permission |
| `w` | Write permission |
| `x` | Execute permission |

---

## 🔢 Linux Single Permission Bits (Symbolic + Octal)

| Symbol | Octal Value | Meaning |
|---------|--------------|----------|
| `---` | 0 | No permissions |
| `--x` | 1 | Execute only |
| `-w-` | 2 | Write only |
| `-wx` | 3 | Write and execute |
| `r--` | 4 | Read only |
| `r-x` | 5 | Read and execute |
| `rw-` | 6 | Read and write |
| `rwx` | 7 | Read, write, and execute |

> Each triplet (for **user**, **group**, and **others**) forms the full permission string,  
> such as `rwxr-xr--`.  
>
> **Example:**  
> `rwx` (7) for user, `r-x` (5) for group, `r--` (4) for others → `rwxr-xr--` (octal **754**)

---

## ✅ Summary

This document explains Linux file permissions in detail using the example file `usergroupadd.sh`.

It covers:

- File ownership, type, and modification details  
- Symbolic (`rwxr-xr-x`) and octal (e.g., `755`) permission representations  
- Differences between regular file and directory permissions  
- Reference tables for quick interpretation of permission bits

---
