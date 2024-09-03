# Secure Linux

## 1. Secure Linux

**Definition**: Securing Linux involves implementing practices and configurations to protect the operating system from unauthorized access, vulnerabilities, and threats.

**Key Practices**:
- **Patch Management**: Regularly update the system and applications to fix security vulnerabilities.
  - **Example**: `sudo apt-get update && sudo apt-get upgrade` (on Debian-based systems).
- **Firewall Configuration**: Use firewall tools to control incoming and outgoing traffic.
  - **Example**: `sudo ufw enable` and `sudo ufw allow ssh` (for allowing SSH traffic).
- **SELinux/AppArmor**: Implement mandatory access controls.
  - **Example**: `getenforce` (check SELinux status).
- **Log Management**: Monitor and review system logs for suspicious activities.
  - **Example**: `tail -f /var/log/auth.log`.

## 2. Manage User and Group Accounts and Related System Files

- **Add User**: `sudo useradd <username>`
  - **Example**: `sudo useradd john` (creates a user named john).
- **Set Password**: `sudo passwd <username>`
  - **Example**: `sudo passwd john` (sets or changes the password for john).
- **Delete User**: `sudo userdel <username>`
  - **Example**: `sudo userdel john` (removes user john).
- **Add Group**: `sudo groupadd <groupname>`
  - **Example**: `sudo groupadd developers` (creates a group named developers).
- **Add User to Group**: `sudo usermod -aG <groupname> <username>`
  - **Example**: `sudo usermod -aG developers john` (adds john to the developers group).

## 3. Configure Linux

- **System Configuration Files**: Located in `/etc` directory.
  - **Example**: `/etc/hostname` (system hostname), `/etc/fstab` (filesystems to mount).
- **Network Configuration**:
  - **Temporary**: `ifconfig <interface> <IP address>` (e.g., `sudo ifconfig eth0 192.168.1.10`).
  - **Permanent**: Edit `/etc/network/interfaces` or use `nmcli` (NetworkManager CLI).

## 4. Apply Command-Line Fundamentals

- **Navigation**: `cd`, `ls`, `pwd`
  - **Example**: `cd /var/log` (change directory to /var/log).
- **File Operations**: `cp`, `mv`, `rm`
  - **Example**: `cp file1.txt backup/` (copy file1.txt to backup directory).
- **Permissions**: `chmod`, `chown`
  - **Example**: `chmod 755 script.sh` (set permissions for script.sh), `chown user:group file.txt` (change ownership).

## 5. Manage Processes

- **View Processes**: `ps`, `top`, `htop`
  - **Example**: `ps aux` (list all processes), `top` (real-time process monitoring).
- **Kill Process**: `kill <PID>`
  - **Example**: `kill 1234` (terminate process with PID 1234).
- **Background/Foreground**: `&`, `bg`, `fg`
  - **Example**: `./script.sh &` (run script.sh in the background).

## 6. Manage the User Experience

- **Shell Customization**: Modify `.bashrc`, `.profile` files.
  - **Example**: Add `export PS1="\u@\h:\w\$ "` to `.bashrc` to customize the command prompt.
- **Environment Variables**: `export <VARIABLE>=<value>`
  - **Example**: `export PATH=$PATH:/usr/local/bin` (add a directory to PATH).
- **User Interface**: Configure desktop environments and user settings (if applicable).
