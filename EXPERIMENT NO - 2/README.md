# Practical Session 2

**Ritheep - 25MVCSD0010**

Adapted from [yagnasribitra-cell](https://github.com/yagnasribitra-cell/OS-LAB-EXPERIMENTS/tree/main/EXPERIMENT%20NO%20-%202). The screenshots are edited examples. No commands were run for this version.

## File Permissions, Process Commands and Shell Scripting

### Aim
To study Linux file permissions, ownership, process management and shell scripting.

### 1. File Permissions
Commands used:
- ls -l
- chmod
- chown
- umask

### 2. Process Management
Commands used:
- ps
- top
- kill
- jobs
- bg
- fg

### 3. Shell Scripting
Created a shell script to automate file management.

Program: file_management.sh

The script:
- Creates a Backup directory.
- Checks whether the directory exists.
- Copies all .txt files from Source.
- Counts the copied files.

### Execution
```bash
chmod +x file_management.sh
./file_management.sh
```

### Expected Output
```text
Backup directory created
Copied: Source/file1.txt
Copied: Source/file2.txt
Copied: Source/file3.txt
Total files copied: 3
```

## Sample Outputs

### 1. File Permissions
![File Permissions](Screenshots/01_file_permissions.png)

### 2. Symbolic Permissions
![Symbolic chmod](Screenshots/02_symbolic_chmod.png)

### 3. Octal Permissions
![Octal Permissions](Screenshots/03_octal_permissions.png)

### 4. File Access Testing
![File Access](Screenshots/04_file_access_test.png)

### 5. Ownership
![Ownership](Screenshots/05_ownership_chown.png)

### 6. Umask
![Umask](Screenshots/06_umask.png)

### 7. Process Monitoring
![Process Monitoring](Screenshots/07_process_monitoring.png)

### 8. Process Control
![Process Control](Screenshots/08_process_control.png)

### 9. Shell Scripting
![Shell Scripting](Screenshots/09_shell_scripting.png)
