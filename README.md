# Critical Thinking Project: Operating System Basics in DevOps Automation and Scaling

## Task 1: Comparison Report – Linux vs. Windows for DevOps Automation

## 1. Introduction

Operating systems play an important role in DevOps because they manage hardware resources, run applications, and support automation tools. In a DevOps environment, choosing the right operating system can improve automation, security, performance, and application deployment.

For a small enterprise deploying a microservices application, Linux and Windows are both suitable options. However, they have different strengths in scripting, package management, and containerization.

This report compares both operating systems to identify the most suitable choice for the company's DevOps environment.

## 2. Comparison of Linux and Windows

| Feature | Linux | Windows |
|---|---|---|
| **Scripting and Automation** | Supports Bash, Python, and shell scripting. Easily automates server administration, deployments, and configuration tasks. | Supports PowerShell, Python, and batch scripting. PowerShell is powerful for automating Windows administration and deployments. |
| **Package Management** | Uses package managers such as APT (Ubuntu/Debian) and YUM/DNF (Red Hat-based distributions) to install and update software efficiently. | Uses package management tools such as Windows Package Manager (winget), Chocolatey, and PowerShell PackageManagement. |
| **Containerization** | Provides strong native support for Docker and Kubernetes through Linux containers. Widely used for microservices deployments. | Supports Docker containers through Windows container technology and can run Linux containers using a Linux environment, commonly through WSL2 or virtual machines. |
| **Cost** | Most distributions are free and open-source, reducing licensing expenses. | Windows Server generally requires licensing, which can increase operational costs. |
| **Security** | Provides user permissions, file ownership, firewall tools, and security features such as SELinux and AppArmor. | Provides security features such as Windows Defender, Active Directory, User Account Control, and NTFS permissions. |
| **Performance** | Generally lightweight and efficient, making it suitable for servers and container workloads. | Can require more system resources, depending on the Windows Server configuration and workloads. |

## 3. Advantages of Linux for DevOps

Linux is widely used in DevOps environments because it provides flexible automation capabilities and strong support for modern development tools.

Its main advantages include:

- **Automation:** Bash scripting allows engineers to automate repetitive tasks such as backups, software installation, system updates, and application deployment.
- **Package Management:** Tools such as APT and DNF make installing, updating, and managing software easier.
- **Containerization:** Linux provides native support for Docker and Kubernetes, making it suitable for deploying and scaling microservices.
- **Cost-effectiveness:** Most Linux distributions are free, helping small businesses reduce infrastructure costs.
- **Security:** Linux provides user accounts, groups, file permissions, and security frameworks that help protect servers and applications.

## 4. Advantages of Windows for DevOps

Windows also provides useful features for enterprise environments, particularly where applications depend on Microsoft technologies.

Its main advantages include:

- **PowerShell Automation:** PowerShell provides powerful scripting capabilities for managing servers, users, and infrastructure.
- **Enterprise Integration:** Windows integrates well with Microsoft services such as Active Directory and Azure.
- **Package Management:** Tools such as winget and Chocolatey simplify software installation and updates.
- **Windows Application Support:** It is suitable for applications that require Windows-specific technologies, such as .NET Framework and Windows Server services.
- **Security Management:** Windows provides built-in security tools and centralized administration features.

## 5. Recommendation: Linux for DevOps Automation

After comparing both operating systems, I recommend **Linux (Ubuntu Server)** as the primary operating system for the company's microservices application deployment.

There are several reasons for this recommendation:

1. **Better Automation Flexibility:** Linux supports Bash and Python scripting, which can automate repetitive infrastructure tasks and application deployments.
2. **Strong Container Support:** Linux works naturally with Docker and Kubernetes, which are essential technologies for building, deploying, and scaling microservices.
3. **Lower Operational Costs:** Ubuntu Server is free and open-source, reducing licensing expenses for a small enterprise.
4. **Efficient Resource Management:** Linux can operate with fewer system resources, allowing more resources to be allocated to applications and containers.
5. **Security and Permissions:** Linux provides flexible user and group permissions, helping administrators control access to sensitive files and system resources.

Windows should still be maintained for applications and services that depend on Microsoft technologies. However, Linux should be the standard platform for new microservices deployments and DevOps automation.

## 6. Conclusion

In conclusion, both Linux and Windows offer useful features for DevOps automation. Windows is particularly beneficial for businesses that rely on Microsoft technologies, while Linux offers greater flexibility, efficient resource usage, strong container support, and cost advantages.

For this small enterprise, **Ubuntu Server is the most suitable choice** for standardizing microservices deployment and automation.

Using Linux alongside tools such as Docker, Kubernetes, Git, and Ansible will help the company build a more secure, scalable, and efficient DevOps environment.

**End of Task 1 – Comparison Report: Linux vs. Windows for DevOps Automation**

# Task 2: Introduction to the Command Line

## Command-Line Guide – Basic Linux Commands

### 1. Introduction

The Linux command line is an important tool for managing servers and performing DevOps tasks. It allows system administrators and DevOps engineers to interact directly with the operating system using text-based commands.

Linux commands help automate repetitive tasks, manage files and directories, configure environments, and maintain applications. In this task, five fundamental Linux commands are explained with their functions, uses, and practical examples in a DevOps environment.

The examples below use **Ubuntu Linux**.

---

### 2. Basic Linux Commands

#### 2.1 `ls` – List Files and Directories

**What it does:**

The `ls` command displays the files and directories in the current working directory.

**Why it is useful:**

It helps DevOps engineers check available files, locate configuration files, and inspect application directories on a Linux server.

**Examples:**

List files and directories:

```bash
ls
```

Display detailed information, including file permissions and ownership:

```bash
ls -l
```

Display hidden files:

```bash
ls -a
```

**DevOps application:**

A DevOps engineer can use `ls` to check whether application deployment files, configuration files, or scripts are present before running a deployment process.

For example:

```bash
ls /var/www/
```

This displays the files and directories inside the web server directory.

---

#### 2.2 `cd` – Change Directory

**What it does:**

The `cd` command allows users to move from one directory to another within the Linux file system.

**Why it is useful:**

It helps administrators navigate between directories when managing applications, configuration files, and system resources.

**Examples:**

Move into the system log directory:

```bash
cd /var/log
```

Move one directory level up:

```bash
cd ..
```

Return to the user's home directory:

```bash
cd ~
```

**DevOps application:**

A DevOps engineer can use `cd` to navigate to an application directory before executing deployment scripts or checking application logs.

For example:

```bash
cd /home/ubuntu/myapp
```

This moves into the application directory where deployment files may be stored.

---

#### 2.3 `mkdir` – Create Directories

**What it does:**

The `mkdir` command creates new directories in the Linux file system.

**Why it is useful:**

It helps organize application files, deployment scripts, backups, and configuration files into separate directories.

**Examples:**

Create a directory named `DevOps`:

```bash
mkdir DevOps
```

Create multiple directories:

```bash
mkdir logs backups scripts
```

Create nested directories:

```bash
mkdir -p projects/microservices/api
```

**DevOps application:**

A DevOps engineer can use `mkdir` to create an organized directory structure for a microservices application.

For example:

```bash
mkdir -p /home/ubuntu/project/{logs,backups,scripts}
```

This creates separate directories for application logs, backups, and automation scripts.

---

#### 2.4 `cat` – Display File Contents

**What it does:**

The `cat` command displays the contents of a text file in the terminal. It can also combine multiple files.

**Why it is useful:**

It allows DevOps engineers to quickly inspect configuration files, scripts, and application information without opening a separate text editor.

**Examples:**

Display the contents of a text file:

```bash
cat notes.txt
```

Display a configuration file:

```bash
cat /etc/hostname
```

Combine two files:

```bash
cat file1.txt file2.txt
```

**DevOps application:**

A DevOps engineer can use `cat` to inspect configuration files before deploying an application.

For example:

```bash
cat /etc/nginx/nginx.conf
```

This displays the Nginx configuration file, allowing the engineer to check server settings.

---

#### 2.5 `rm` – Remove Files and Directories

**What it does:**

The `rm` command deletes files and directories from the Linux file system.

**Why it is useful:**

It helps administrators remove unnecessary files, temporary files, and outdated deployment resources to keep servers organized.

**Examples:**

Delete a file:

```bash
rm oldfile.txt
```

Delete an empty directory:

```bash
rmdir oldfolder
```

Delete a directory and its contents:

```bash
rm -r oldfolder
```

**DevOps application:**

A DevOps engineer can use `rm` to remove outdated temporary files after a deployment or clean up unnecessary application resources.

For example:

```bash
rm /home/ubuntu/myapp/temp.log
```

This deletes the temporary log file.

**Important security note:**

The `rm` command permanently removes files in normal Linux usage. Always check the file path before executing deletion commands. Avoid using `rm -rf` unless absolutely necessary because it can delete large amounts of data.

---

### 3. Summary of Linux Commands

| Command | Function | DevOps Application |
|---|---|---|
| `ls` | Lists files and directories. | Checking deployment files. |
| `cd` | Changes directories. | Navigating to application folders. |
| `mkdir` | Creates directories. | Organizing project files and backups. |
| `cat` | Displays file contents. | Inspecting configuration files. |
| `rm` | Removes files and directories. | Cleaning up temporary files. |

---

### 4. Practical Exercise: Managing a DevOps Project Directory

The following example combines all five commands to demonstrate how a beginner can manage a simple project directory on an Ubuntu server.

**Step 1: Create a project directory.**

```bash
mkdir DevOpsProject
```

**Step 2: Navigate into the directory.**

```bash
cd DevOpsProject
```

**Step 3: Create a directory for deployment scripts.**

```bash
mkdir scripts
```

**Step 4: Create a text file containing project information.**

```bash
echo "My first DevOps project" > info.txt
```

**Step 5: View the file contents.**

```bash
cat info.txt
```

Expected output:

```text
My first DevOps project
```

**Step 6: List the project files.**

```bash
ls -l
```

**Step 7: Remove the information file.**

```bash
rm info.txt
```

**Step 8: Confirm that the file has been removed.**

```bash
ls
```

Expected output:

```text
scripts
```

---

### 5. Conclusion

In conclusion, learning basic Linux command-line operations is an essential foundation for working in a DevOps environment. Commands such as `ls`, `cd`, `mkdir`, `cat`, and `rm` help engineers manage files, navigate directories, organize application resources, inspect configurations, and remove unnecessary files.

These commands are particularly useful when managing Linux servers because they allow tasks to be performed quickly without relying on a graphical user interface.

As the company develops its DevOps automation environment, understanding these commands will help engineers progress towards more advanced activities such as Bash scripting, automated deployments, server configuration, and container management using Docker.

![Screenshot-1](Screenshot-1.png)

# Task 3: Understanding OS Users and Permissions

## User Management and Permissions Documentation

### 1. Introduction

User management and file permissions are important parts of Linux operating system security. They help system administrators control who can access files, directories, and system resources.

In a DevOps environment, several engineers may work on the same server, managing applications, configuration files, and deployment scripts. Without proper access control, unauthorized users could access sensitive information, modify important files, or delete application resources.

This task demonstrates how to create a new Linux user, modify file permissions using `chmod`, and verify file ownership and permissions using `ls -l`.

The examples below use **Ubuntu Linux**.

---

### 2. Step 1: Create a New User

**Command:**

The `adduser` command creates a new user account on a Linux system.

```bash
sudo adduser devopsuser
```

**Explanation:**

- `sudo` runs the command with administrator privileges.
- `adduser` creates a new user account.
- `devopsuser` is the username being created.

After executing the command, Ubuntu will request a password and some optional user information.

**Expected result:**

The system creates a new user account called `devopsuser`.

To verify that the user exists, execute:

```bash
id devopsuser
```

This displays the user's ID (UID), group ID (GID), and group memberships.

**DevOps application:**

A DevOps administrator can create separate accounts for team members so that each engineer has an individual login. This improves accountability because activities can be associated with specific user accounts.

---

### 3. Step 2: Create a File for Permission Testing

Before modifying permissions, create a directory and a sample file.

**Command:**

```bash
mkdir DevOpsProject
```

Navigate into the directory:

```bash
cd DevOpsProject
```

Create a sample configuration file:

```bash
sudo touch config.txt
```

Assign ownership to the new user:

```bash
sudo chown devopsuser:devopsuser config.txt
```

**Explanation:**

- `mkdir` creates a project directory.
- `cd` navigates into the directory.
- `touch` creates an empty file.
- `chown` changes the file owner and group.

**DevOps application:**

Configuration files often contain important application settings. Assigning ownership to the appropriate user helps ensure that only authorized team members can manage specific resources.

### 4. Step 3: Modify File Permissions Using chmod

#### What is chmod?

The `chmod` command changes file and directory permissions in Linux. It controls whether the owner, group, and other users can read, write, or execute a file.

Linux uses three main permission types:

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | Allows users to view file contents. |
| Write | `w` | Allows users to modify file contents. |
| Execute | `x` | Allows users to execute a file or access a directory. |

Linux permissions are divided into three categories:

- **Owner (u):** The user who owns the file.
- **Group (g):** Users belonging to the file's assigned group.
- **Others (o):** All other users.

#### Example 1: Give the owner full access

```bash
sudo chmod 700 config.txt
```

**Explanation:**

- Owner: Read, write, and execute.
- Group: No permissions.
- Others: No permissions.

This restricts access to the file owner.

#### Example 2: Allow the owner to read and write, and the group to read only

```bash
sudo chmod 640 config.txt
```

**Explanation:**

- Owner: Read and write.
- Group: Read only.
- Others: No permissions.

This is useful when a DevOps engineer needs to modify a configuration file while allowing other authorized team members to view it.

#### Example 3: Give everyone read access, but only the owner write access

```bash
sudo chmod 644 config.txt
```

**Explanation:**

- Owner: Read and write.
- Group: Read only.
- Others: Read only.

This permission is commonly used for non-sensitive configuration or documentation files.

**DevOps application:**

Using `chmod` helps protect important files such as deployment scripts, configuration files, and application resources. It reduces the risk of unauthorized modifications.

**Security recommendation:** For sensitive configuration files, use restrictive permissions such as `600` or `640`, depending on which users need access. Avoid granting unnecessary permissions.

### 5. Step 4: Verify File Ownership and Permissions Using ls -l

After modifying permissions, use `ls -l` to check whether the changes were successful.

**Command:**

```bash
ls -l config.txt
```

**Example output:**

```text
-rw-r----- 1 devopsuser devopsuser 0 Dec 10 10:00 config.txt
```

**Explanation of the output:**

| Section | Meaning |
|---|---|
| `-` | Indicates that the item is a regular file. |
| `rw-` | The owner can read and write. |
| `r--` | The group can read only. |
| `---` | Other users have no permissions. |
| `devopsuser` | File owner. |
| `devopsuser` | Assigned group. |
| `config.txt` | File name. |

The permission string `-rw-r-----` represents permission value `640`.

This confirms that the owner has read and write access, the group has read access, and other users have no access.

**DevOps application:**

A DevOps engineer can use `ls -l` to audit file permissions and ownership before deploying applications. This helps identify files that may have excessive permissions or incorrect ownership.

### 6. Step 5: Additional User and Permission Management Commands

The following commands are also useful when managing users on Linux servers.

| Command | Purpose | Example |
|---|---|---|
| `passwd` | Changes the user's password. | `sudo passwd devopsuser` |
| `usermod -aG sudo` | Adds the user to the sudo group. | `sudo usermod -aG sudo devopsuser` |
| `deluser` | Deletes a user account. | `sudo deluser devopsuser` |
| `chown` | Changes file ownership. | `sudo chown devopsuser config.txt` |
| `chmod` | Changes file permissions. | `sudo chmod 640 config.txt` |
| `id` | Displays user and group information. | `id devopsuser` |

**Security note:** Only grant sudo privileges to users who genuinely need administrative access. Standard users should not automatically receive administrator permissions.

### 7. How User Management and Permissions Improve DevOps Security

Managing users and permissions improves security in several ways:

**1. Prevents unauthorized access**

Creating individual user accounts ensures that only authorized people can access the server and its resources.

**2. Protects sensitive information**

Using `chmod` restricts access to important files, including application configurations, credentials, and deployment scripts.

**3. Improves accountability**

Individual accounts make it easier to identify which user performed particular administrative activities.

**4. Reduces security risks**

Following the principle of least privilege ensures that users only receive the permissions required to perform their jobs.

**5. Supports team collaboration**

Linux groups allow multiple engineers to share access to specific project files without giving everyone full administrative privileges.

### 8. Conclusion

In conclusion, Linux user management and file permissions are essential for maintaining a secure DevOps environment.

The `adduser` command allows administrators to create individual user accounts, while `chmod` controls access to files and directories. The `ls -l` command helps verify file ownership and permissions.

These operations help protect sensitive information, prevent unauthorized changes, and improve accountability when multiple engineers work on the same infrastructure.

For the company, implementing proper user management and permission controls will provide a stronger security foundation as it expands its automation and microservices deployment environment.

![Screenshot-2](Screenshot-2.png)
