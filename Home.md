Welcome to the Learn-Bash wiki!

## Linux, Shell, Bash
### Linux:
What: An open-source operating system kernel.
Function: Manages hardware and provides the base for various Linux distributions.
### Shell:
What: A command-line interface that interacts with the operating system.
Function: Interprets and executes user commands; examples include Bash, sh, and zsh.
### Bash:
What: A specific shell (Bourne Again Shell).
Function: An enhanced version of the Bourne Shell with additional features; commonly used in Linux.


### Shell Scripting:

Shell scripting involves creating text files containing shell commands.

**Uses of Shell Scripts:**
1. Automating Tasks: Shell scripts serve as a complete programming language, offering features like loops, variables, functions, etc.
2. Moving and Renaming Files.
3. System Administration: Shell scripts are used extensively in managing system processes.

**Limitations of Shell Scripts:**
- Complex calculations.
- Handling complex (binary) data.
- No graphical user interface (GUI).

### Types of Shells:

- **sh**: The Bourne shell.
- **bash**: The Bourne Again shell, which is the default shell on most Linux distributions.
- **zsh**: The Z shell, known for its powerful features and customization options.

---
### Basic Shell Commands:

- **cd**: Change directory. Used to navigate between directories.
- **ls**: List files and directories in the current directory.
- **ls -l**: displaying detailed information including permissions, ownership, size, and modification date/time, each entry on a separate line.
- **pwd**: Print working directory. Shows the current directory path.
- **cp**: Copy files and directories.
- **mv**: Move or rename files and directories.
- **rm**: Remove files and directories.
- **mkdir**: Make directory. Creates a new directory.
- **rmdir**: Remove directory. Deletes an empty directory.
- **touch**: Create empty files or update file timestamps.
- **cat**: Concatenate and display files' contents.
- **echo**: Print text or variables to the terminal.
- **printf**: Print formatted text.
- **grep**: Search for specific patterns in files.
- **sed**: Stream editor. Used for text manipulation.
- **awk**: Pattern scanning and text processing tool.
- **sort**: Sort lines of text files.
- **uniq**: Filter adjacent matching lines from input.
- **chmod**: Change file permissions.
- **chmod u+x [Filename]**: Adds execute permission to the file for the user.
- **chown**: Change file ownership.
- **ps**: Display information about running processes.
- **kill**: Terminate processes or send signals to processes.
- **jobs**: List active jobs.
- **bg**: Move a job to the background.
- **fg**: Bring a job to the foreground.
- **tar**: Archive files into a tarball.
- **gzip/gunzip**: Compress or decompress files.
- **head -n 5 [file.txt/.svc/xl]**: Show the first 5 lines of the file.
- **nano [filename.sh]**: Create a new file and enter the details in it.
- **shellcheck [filename]**: Check the shell file for any errors.

### File Permissions:

- `-rwxr-xr-x`: File permissions representation.
- `d`: Indicates a directory.
- `-`: Indicates a regular file.
- `r`: Read permission.
- `w`: Write permission.
- `x`: Execute permission.

### Variables:

- `variable_name=variable_value`: Assign the value to a variable.
- `echo $variable_name`: Call the variable. (Shell does not have data types, they store strings)
- `export MY_VARIABLE="Hello"`: Sets a variable as an environment variable, making it available to child processes.

### Sample Shell Script:

```bash
if [ 10 -gt 5 ]; then
    echo "10 is greater than 5"
else
    echo "10 is not greater than 5"
fi
```

This script checks if 10 is greater than 5 and prints the appropriate message.






Feel free to adjust the formatting as needed for your wiki. Let me know if you need further modifications!