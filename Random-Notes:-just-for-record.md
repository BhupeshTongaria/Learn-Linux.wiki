# 🧑‍💻 RHEL 9 System Administration Course

---

- linux is a software that makes up an OS kernel,  
  kernel is what connects the hardware to the software [database,]  
- distro:  
- Redhat:  
- free and open source software:  
- fedora  
- centos  
- centos stream:  
- alma linux  
- rocky linux  
- Debian  
- canonical Ubuntu  
- systemd and service manager  
- rpm : dnf [yum] > Rocky  
- dpkg : apt > ubuntu  
- Firewalld  
- SELinux  

---

## Installing RHEL

virtual box, docker container images, KVM hypervisor

- How to install Linux distro's on my machine, should I use a VirtualBox?  
- I can directly use the RHEL for free by using an account  

---

## Networking & Access

- `ip addr`  
- telnet protocol  
- ftp — why hackable  
- IBM  
- openSSH > why secure  
- login ways using ssh  

---

## Finding Your Way Around the Linux System

- `pwd`, `ls`  
- symbolic links in `cd /`  
- one line def about all the system files in linux `/bin`, `/sbin/`, `/lib`, `/boot`  
- `tree` command > amazing  

---

## Module 2 :  

### Accessing and Navigating Through Shell

- `echo $SHELL`  
- `less` command  
- `alias` ?  
- `echo $PATH`  
- `export A=b`  
- `bashrc` file  

---

### Managing Shell Processes

- systemd services  
- `ps aux | grep python > a.txt`  
- `kill PID`  
- `less`  

---

### Using Basic Shell Scripts

- `nano` / `vim` / `vi`  
- `nano script.sh`  
- `df -h`  
- `free -h`  

---

### Managing Users and Groups

- Linux has many users simultaneously: root, admin, abc  
- `sudo useradd -m btongaria`  
- `sudo passwd btongaria`  
- `cat /etc/passwd | grep btongaria`  
- `/etc/shadow` file [for passwords]  
- `sudo groupadd developers`  
- `sudo usermod -aG developers btongaria`  
- `cat /etc/group | grep developers`  
  > [now, btongaria should already be a member in this group]  
- `groups btongaria`  
- `sudo userdel -r btongaria`  
- `sudo groupdel developers`  

---

### Controlling Password Through Password Management

- `sudo passwd -l fchoudary` [lock password]  
- `sudo chown -R btongaria:developers /home/fchoudary`  
- `less /etc/login.defs` [set conditions for password]  
- `less pwquality.defs`  
- `pwmake 128`  

---

---

### Automating New User Creation

* that script is really good.

```bash
#!/bin/bash

# Prompt for username and group name
read -p "Enter the username: " username
read -p "Enter the group name: " groupname

# Create group and user, then add user to group
sudo groupadd "$groupname"
sudo useradd -m -g "$groupname" "$username"

# Set a temporary password
temp_password="Temp@2025"
echo "$username:$temp_password" | sudo chpasswd

# Force password reset on first login
sudo passwd -e "$username" >/dev/null 2>&1

# Set password aging policies
sudo chage -M 90 -W 7 -I 30 "$username"

# Confirmation message
echo -e "\n✅ User '$username' successfully created and added to group '$groupname'."
echo "🔐 Temporary password: $temp_password"
echo "⚠️ User must change password on next login."
```

### Managing File and Object Access and Security

* `chmod` changes file permissions, while `chown` changes file ownership.`
* `sudo chgrp developers folder1/`
* `[sudo chown :developers folder1/]`
  **Understanding Linux permissions:** `s` and `t` permissions (specials)

```
drwxrwxrwx btongaria btongaria file.txt
```

### Questions to Jose

1. Where should I install Linux distro for practice?
2. Who selects the distro to be used, and why do we have different ones (Fedora, Rocky, etc.)?
3. How does the user and group thing work in our case? I don't see user `btongaria` in `/etc/passwd`. It must be a shared file — which one is it? Explain.
4. Can I login and use GitHub Copilot?
5. Who chooses which Linux distro is installed?
6. Understand the use case for each in my company — why do we use Rocky Linux and do all those updates?
7. How to install Linux distro on my machine — should I use a VirtualBox?

> I understood one thing — I won’t be able to mug up thousands of things at once. It takes some time, and the best way to learn it is either by **doing it** or by **taking a course**, then **practice and make notes**.

