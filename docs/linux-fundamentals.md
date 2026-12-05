---
title: "Linux fundamentals"
description: "Everyday commands, the filesystem, editors, SSH and shell productivity."
---

# Linux fundamentals

Everyday commands, the filesystem, editors, SSH and shell productivity.

## Terminal text editors

Some common text editors available within the terminal are nano, vi, vim, and emacs.

Nano is a simple and user-friendly text editor, with a basic interface and easy-to-remember keyboard shortcuts. It is often used for quick edits or when someone is new to the terminal.

Vi is a text editor that has been around since the early days of Unix. It has a steeper learning curve compared to nano, but is very powerful and efficient once mastered. Vi is often used by system administrators or programmers for editing code or system configuration files.

Vim is an improved version of Vi, with additional features and functionality. It has a similar interface and command structure to Vi, but with more advanced capabilities, such as syntax highlighting and plug-ins.

Emacs is a highly customizable text editor that can be used for a variety of purposes, including text editing, code development, and document formatting.

## SSH

SSH (Secure Shell) is a type of network protocol used to establish a secure, encrypted connection between two devices. It uses TCP port 22 to transfer data securely between the devices. This is important because it can help protect against eavesdropping attacks, which are when someone tries to intercept or listen in on the data being transmitted over a network.

SSH can be used to secure a wide range of devices and systems, including routers, SFTP servers, switches, and any other vulnerable programs that might be running on a system. However, it is most commonly used in Linux-based systems.

For Windows users, there are programs like FileZilla and PuTTY that have been ported to Windows and support SSH connectivity. These programs provide an easy-to-use interface for connecting to Linux-based systems using SSH.

## Hardening by role, root and SELinux

When configuring a network to allow a single computer on a particular jack, the best way to achieve this is by using sticky ports. Sticky ports allow a network administrator to set up the network in a way that locks a particular jack or port to a specific computer by designating its MAC address. This means that if any other computer tries to plug into that port, the port will shut down and prevent unauthorized access.

In Linux, an admin account, also known as root, has more power and permissions over a standard user account. While some tasks may require root access to perform, many basic tasks can be done with standard user permissions.

For a central data server that stores sensitive human resources data, it's important to use a secure distribution. CentOS and Debian are good choices as they prioritize security and use SELinux by default to enhance protection.

For a public web server that needs to run quickly and handle large amounts of traffic, there are many distributions that could work, but Fedora and Ubuntu Server are among the best choices as they are well-supported and optimized for high performance.

For an IT audit workstation that is specifically designed for performing security assessments, Kali Linux should be used as it comes with pre-installed security tools and software.

For a user workstation that needs basic productivity software such as an email client, web browser, and text editor, Ubuntu Desktop should be used as it comes with a GUI and all the necessary software pre-installed.

In SELinux, every action performed by a subject (e.g., a process) on an object (e.g., a file) is checked against a set of policies in the SELinux policy database. If the action is allowed, it is granted permission. If the action is not allowed, an AVC (Access Vector Cache) denied message is logged.

## Filesystem layout

The file system structure of Linux follows certain conventions for organizing and storing different types of files. Unlike Windows and Mac machines, Linux has a consistent file system structure across distributions. This means that if a beginner IT student learns about the file system structure on one distribution, they can apply that knowledge to other distributions they encounter. For example, user applications are typically stored in /usr/bin on all distributions.

Additionally, popular Linux distributions use the bash shell by default. This means that the command line tools and techniques that a beginner IT student learns on one distribution can be used on other distros as well. This can be useful for IT professionals who work with multiple distributions and need to use the command line interface for tasks such as file management, user administration, and system troubleshooting.

The root directory (/) is the top-level directory that contains all other directories and files in the file system.

/bin directory contains the essential command-line utilities that are required for the system to boot and run properly.

/home directory contains the user's private files, such as documents, pictures, and music.

/etc directory contains configuration files that define how the system runs and who can use it.

/sbin directory contains system binaries that are essential for system maintenance and administrative tasks.

## SSH keys

SSH key is a type of authentication method used in the Secure Shell (SSH) protocol to securely authenticate and authorize access to remote computer systems. An SSH key is a pair of cryptographic keys, consisting of a public key and a private key. The public key is shared with the remote computer system, while the private key is kept securely on the local computer.

SSH keys are considered more secure than traditional password-based authentication methods because they are more difficult to guess or intercept. They also allow for automated, scripted access to remote systems, which can be useful for system administrators and other IT professionals who need to manage large numbers of remote systems.

## Data units, packages and sudo

**Data units:**

1. Bit: The smallest unit of digital data, represented by a 0 or 1.

2. Byte: A group of 8 bits, used to represent a single character of data. For example, the letter "A" is represented by the byte 01000001.

3. Kilobyte (KB): Approximately 1,000 bytes. This is a common unit for measuring the size of small text files or images.

4. Megabyte (MB): Approximately 1 million bytes. This unit is used to measure the size of larger files such as videos, music files, or high-resolution images.

5. Gigabyte (GB): Approximately 1 billion bytes. This unit is used to measure the size of even larger files, such as operating system installations or large databases.

6. Terabyte (TB): Approximately 1 trillion bytes. This is a common unit for measuring the size of hard drives or other large data storage devices.

7. Petabyte (PB): Approximately 1 quadrillion bytes. This unit is used to measure the size of large data sets, such as those used in scientific research or big data analysis.

8. Exabyte (EB): Approximately 1 quintillion bytes. This is an extremely large unit of data and is typically only used in specialized fields such as astronomy or genomics.

9. Zettabyte (ZB): Approximately 1 sextillion bytes. This unit of data is almost unimaginably large and is rarely used outside of theoretical discussions of data storage and processing.

10. Yottabyte (YB): Approximately 1 septillion bytes. This unit of data is beyond the current limits of technology and is mostly used in science fiction or as a thought experiment.

```bash
apt install chromium-browser -y
```

Commands for using "sudo" to gain temporary root access on a Linux system:

1. "whoami": This command shows you the username of the currently logged in user.

2. "su": This command allows you to switch to another user, typically the root user, by entering that user's password.

3. "sudo": This command allows you to execute a single command with root privileges. You'll be prompted to enter your own password, rather than the root password.

4. "sudo -l": This command lists the sudo privileges for the current user, including what commands they are allowed to run with sudo.

5. "visudo": This command opens the sudoers file for editing. The sudoers file is used to control which users can run which commands with sudo privileges. It's important to be very careful when editing this file, as any mistakes can have serious security implications.

## Practice: OverTheWire Bandit

https://overthewire.org/wargames/bandit/

```bash
ssh -l bandit0 -p 2220 bandit.labs.overthewire.org
```

## Everyday commands

1. "ls" is used to list the contents of a directory. The "-a" option shows hidden files, "-l" shows detailed information, and "-h" shows file sizes in a human-readable format.

2. "cat" is used to display the contents of a file on the terminal. This command is often used to quickly view the contents of a file or to concatenate multiple files into one.

3. "cp" is used to copy files or directories. The "-r" option is used to copy directories recursively, "-i" prompts before overwriting existing files, and "-p" preserves file attributes.

- "-a": shows hidden files that start with a dot (.)
- "-l": shows detailed information such as file permissions, owner, size, and creation date
1. "cd" - change directory. This command allows you to move to a different directory. If you don't specify a directory, it takes you to your home directory.
2. "mkdir" - create a new directory. This command creates a new directory in the current directory. The options are:
- "-p": creates parent directories if they don't exist
- "-m": sets the directory permissions

1. mv: The command "mv" is used to move or rename files or directories. The `-v` (verbose) option prints each file as it is moved, and `-i` asks before overwriting.

2. rmdir: The command "rmdir" is used to remove an empty directory.
    1. `rm -rf DIRECTORY` removes a directory and everything in it, without asking. Double-check the path first.

3. top: The command "top" is used to display the real-time system performance and the processes running on the system.

4. ps: The command "ps" is used to display the processes running on the system. Real world work connection: A user wants to view all the processes running on the system. The command to execute is: "ps -aux".

1. chmod: This command is used to change the permissions of a file or directory. For example, if you want to give read and write permissions to the owner of a file named file.txt, you can use the command chmod 600 file.txt.

2. chown: This command is used to change the ownership of a file or directory. For example, if you want to change the ownership of a file named file.txt to a user named john and a group named users, you can use the command chown john:users file.txt.

3. grep: This command is used to search for a specific pattern in a file. For example grep apple fruits.txt

4. find: This command is used to search for files and directories based on various criteria such as name, type, and size. For example, if you want to find all text files in the current directory and its subdirectories, you can use the command find . -type f -name "*.txt"

- touch: A web developer may use the touch command to create a new HTML or CSS file for a website.

## More everyday commands

1. kill - A command used to terminate a running process by its process ID (PID). Example: To terminate a process with PID 1234, use the command "kill 1234".
2. ping - A command used to test the connectivity between two devices over a network by sending packets and receiving responses. Example: To send 5 packets to google.com, use the command "ping -c 5 google.com".
3. Ping - A tool used to measure the latency (delay) of a network connection. Example: To measure the latency of a network connection to google.com, use the command "Ping google.com".
4. wget - A command used to download files from the internet. Example: To download a file from https://example.com/file.txt, use the command "wget https://example.com/file.txt".
5. curl - A command used to transfer data from or to a server. Example: To download a file from https://example.com/file.txt and save it with the same name, use the command "curl https://example.com/file.txt".
6. scp - A command used to securely copy files between two devices over a network. Example: To copy a file named file.txt to a remote server with the IP address 192.168.1.100 and the destination path /path/to/destination, use the command "scp file.txt user@192.168.1.100:/path/to/destination".
7. ssh - A command used to connect to a remote device securely and execute commands. Example: To connect to a remote server with the IP address 192.168.1.100 and the username "user", use the command "ssh user@192.168.1.100".
8. sudo - A command used to execute a command as a superuser (root). Example: To execute a command as a superuser, use the command "sudo command".
9. chown - A command used to change the owner of a file or directory. Example: To change the owner of a file named file.txt to the user "user" and the group "group", use the command "chown user:group file.txt".
10. chmod - A command used to change the permissions of a file or directory. Example: To set the permissions of a file named file.txt to 755 (rwxr-xr-x), use the command "chmod 755 file.txt".
11. find - A command used to search for files or directories that match specific criteria. Example: To find all the files in the /home/user directory that have the name "file.txt", use the command "find /home/user -name file.txt".

"mkdir" command, which creates a new directory. The command has the option "-p" to create any necessary parent directories if they do not already exist. For example, "mkdir directory_name" would create a new directory with the specified name in the current directory, while "mkdir -p /path/to/directory" would create a new directory with the specified path, including any necessary parent directories.

12. rm (remove files or directories): The rm command is used to remove files or directories from the system. The -r option is used to remove directories and their contents recursively, and the -f option is used to force removal without prompting for confirmation. For example, you can use the command "rm -r directory_name" to remove the directory with the specified name in the current directory and all its contents.
13. cp (copy files or directories): The cp command is used to copy files or directories to a different location. The -r option is used to copy directories and their contents recursively, and the -f option is used to force overwrite without prompting for confirmation. For example, you can use the command "cp file.txt /path/to/destination" to copy the file with the specified name to the specified destination path.
14. mv (move or rename files or directories): The mv command is used to move or rename files or directories. The command can be used to move a file or directory to a new location, or to rename a file or directory. There are no options for the mv command.

15. touch is a command used to create a new empty file or update the modification timestamp of an existing file.

16. cat is a command used to display the contents of a file on the terminal. It can also be used to concatenate multiple files and display their contents. The -n option can be used to number the output lines. cat is useful when you need to quickly view the contents of a file without opening it in an editor.

## /var and /tmp

/var directory contains files that change over time, such as log files, spool directories, and temporary files.

/tmp directory contains files that are only needed for a short period of time, such as temporary files used by applications.

## wc, find and "everything is a file"

The `man wc -w` command is used to count the number of words in a file. This is useful when you want to know the total number of words in a document or piece of text.

The "find" command is used to search for files and directories in a given location based on various criteria. Here are some explanations for the specific options used:

- "-type": this option is used to specify the type of file to search for. The available types are: "f" for regular files, "d" for directories, "l" for symbolic links, etc.

- "-name": this option is used to search for files or directories that match a specific name. The search is case-sensitive.

- "-iname": this option is used to search for files or directories that match a specific name, but the search is case-insensitive.

- "/": this is the starting point for the search, which is the root directory of the file system.

The concept of "Everything is a file" in Linux means that everything, including hardware devices, directories, and processes, is represented as a file in the system. This allows small, single-purpose programs to be created and chained together to perform complex tasks. This approach avoids the need for captive user interfaces, making it easier to automate tasks through scripting.

Configuration data is stored in text files, making it easy to modify and automate configuration changes. All configuration files for various services running on the Linux operating system are stored in one or more text files. Linux offers many different tools that can be combined to work together, enabling us to carry out large and complex tasks such as processing or filtering specific data results.

Linux is designed to work mainly with the shell or terminal, which gives the user greater control over the operating system. By using the terminal, users can interact with the system at a low level, issuing commands and scripts to automate tasks. For example, the /etc/passwd file, which stores all users registered on the system, can be accessed and modified using command-line tools in the terminal.

## Components of a Linux system

The Boot Loader is a program that runs when the computer starts up and is responsible for loading the operating system. For example, Parrot Linux uses the GRUB Bootloader.

The OS Kernel is the core component of the operating system that manages system resources, such as hardware devices.

Daemons are background services that run continuously, ensuring that important functions, such as scheduling and printing, are working correctly. These small programs load after we boot or log into the computer.

The OS shell is the command-line interface between the user and the operating system. It allows the user to interact with the operating system and execute commands. Examples of shells include Bash, Tcsh/Csh, Ksh, Zsh, and Fish.

Graphics Server is responsible for managing graphical applications and providing a graphical interface to the user. X-server is a graphical sub-system that allows graphical programs to run locally or remotely.

Utilities are programs that perform specific functions for the user or other programs. These can include file and web browsers, which allow users to manage files and browse the internet.

## Window managers and desktop environments

Window Manager is responsible for managing windows, icons, and other graphical user interface elements. Desktop environments, such as GNOME, KDE, MATE, Unity, and Cinnamon, are examples of window managers.

GNOME, KDE, MATE, Unity, and Cinnamon are all desktop environments for Linux. A desktop environment is a collection of software that provides a graphical user interface (GUI) for users to interact with their computers.

GNOME is a popular desktop environment that is known for its simplicity and elegance. It is designed to be easy to use and to provide a consistent user experience across different devices. GNOME is the default desktop environment for many Linux distributions, including Fedora, Ubuntu, and elementary OS.

KDE is another popular desktop environment that is known for its power and flexibility. It offers a wide range of features and customization options, making it a good choice for users who want a lot of control over their computing environment. KDE is the default desktop environment for many Linux distributions, including Kubuntu and OpenSUSE.

MATE is a desktop environment that is based on the GNOME 2 codebase. It is designed to be a more traditional desktop environment than GNOME 3, and it offers a number of features that are popular with users of older versions of GNOME. MATE is the default desktop environment for many Linux distributions, including Linux Mint and Zorin OS.

Unity was the default desktop environment for Ubuntu until 2017. It is a highly integrated desktop environment that is designed to take advantage of the features of the Unity shell. Unity is no longer actively developed, but it is still available for use on older versions of Ubuntu.

Cinnamon is a desktop environment that was developed as a fork of GNOME Shell. It is designed to be a more traditional desktop environment than GNOME Shell, and it offers a number of features that are popular with users of older versions of GNOME. Cinnamon is the default desktop environment for Linux Mint.

The best desktop environment for you will depend on your individual needs and preferences. If you are looking for a simple and elegant desktop environment, then GNOME is a good choice. If you are looking for a powerful and flexible desktop environment, then KDE is a good choice. If you are looking for a traditional desktop environment, then MATE is a good choice. If you are looking for a desktop environment that is integrated with the Unity shell, then Unity is a good choice. If you are looking for a desktop environment that is similar to Windows, then Cinnamon is a good choice.

## Layers of the operating system

The Linux operating system is divided into several layers, each with its own function.

At the lowest level is the Hardware layer, which includes all the physical devices that make up the system, such as the CPU, hard drive, and RAM.

Above that is the Kernel layer, which is responsible for managing the hardware resources and providing a virtualized environment for different processes to run in. It acts as the bridge between the hardware and the software layers of the system.

The Shell layer is where the user interacts with the operating system. It provides a command-line interface that allows the user to execute commands and access the kernel's functions. The Shell is the user's gateway to the operating system.

The System layer is where all of the operating system's functionality is made available to the user. This includes services, utilities, and applications that allow the user to perform tasks and interact with the system.

The Linux operating system has a hierarchical file system that organizes files and directories in a specific way. At the top level of this file system is the root directory, denoted by "/".

## Important directories

The following are some important directories within the Linux file system:

- /bin: This directory contains essential command binaries. These binaries are necessary for the basic functioning of the system.

- /boot: This directory contains the files necessary to boot the Linux operating system, such as the bootloader and the kernel.

- /dev: This directory contains device files that represent hardware devices attached to the system. Applications can access these device files to interact with the hardware.

- /etc: This directory contains local system configuration files. These files are used to configure various aspects of the operating system and installed applications.

- /home: This directory contains subdirectories for each user on the system. Each user can store personal files and data in their respective subdirectory.

- /lib: This directory contains shared library files that are required for system boot and execution.

- /media: This directory contains mount points for removable media devices, such as USB drives.

- /mnt: This directory is used as a temporary mount point for regular filesystems.

- /opt: This directory is used to store optional files, such as third-party software.

- /root: This directory is the home directory for the root user.

- /sbin: This directory contains executables used for system administration, such as the binary system files.

- /tmp: This directory contains temporary files that may be created by the system or applications. Files stored in this directory are generally cleared upon system boot.

- /usr: This directory contains executables, libraries, man files, and other data used by user applications.

- /var: This directory contains variable data files, such as log files, email in-boxes, web application-related cron files, and more.

## The shell prompt and special characters

The prompt in a shell is the text that appears before the cursor when waiting for user input. It can be customized using special characters and variables in the shell's configuration file.

Some of the special characters that can be used in the prompt include:

- \d, which represents the current date in the format "Mon Feb 6"
- \D{format}, which represents the current date in a custom format, such as "YYYY-MM-DD"
- \h, which represents the full hostname of the computer
- \j, which represents the number of jobs managed by the shell
- \n, which inserts a newline character
- \r, which inserts a carriage return character
- \s, which represents the name of the shell
- \t, which represents the current time in 24-hour format
- \T, which represents the current time in 12-hour format
- \w, which represents the current working directory's full path
- \u, which represents the current username

- To install packages using apt install, you can use the following command:
- sudo apt install package_name
- To audit passwords using john the ripper, you can use the following command:
- john /etc/shadow
- To elevate privileges with sudo and su, you can use the following commands:
- sudo command to run a command as root
- su user_name to switch to the user account named user_name

## Compound commands, aliases and $PATH

Compound commands using &&, |, and file redirects:

1. Using `&&`:
   - Example 1: Execute multiple commands sequentially, where the next command runs only if the previous one succeeds.

```bash
command1 && command2 && command3
```

   - Example 2: Run a command and redirect both standard output and standard error to a file.

```bash
command > output.txt 2>&1 && echo "Command executed successfully"
```

2. Using `|`:
   - Example 1: Pipe the output of one command as input to another command.

```bash
command1 | command2
```

   - Example 2: Search for a specific pattern in a file using `grep` and then count the occurrences using `wc`.

```bash
grep "pattern" file.txt | wc -l
```

3. File redirects:
   - Example 1: Redirect standard output to a file, overwriting its content if it exists.

```bash
command > output.txt
```

   - Example 2: Append standard output to a file, preserving its content if it exists.

```bash
command >> output.txt
```

Creating and saving alias commands to ~/.bashrc:

To create and save alias commands to your `~/.bashrc` file, follow these steps:

1. Open the `~/.bashrc` file in a text editor.

```bash
nano ~/.bashrc
```

2. Add your alias command(s) in the file using the following syntax:

```bash
alias alias_name='command'
```

3. Save and exit the file.

4. To apply the changes, either open a new terminal or run the following command:

```bash
source ~/.bashrc
```

Editing $PATH variables to include a custom ~/scripts directory:

To edit the $PATH variable to include a custom `~/scripts` directory, follow these steps:

1. Open the `~/.bashrc` file in a text editor.

```bash
nano ~/.bashrc
```

2. Add the following line at the end of the file:

```bash
export PATH="$PATH:~/scripts"
```

3. Save and exit the file.

4. To apply the changes, either open a new terminal or run the following command:

```bash
source ~/.bashrc
```

Now, any executable scripts placed in the `~/scripts` directory can be run directly from the command line without specifying the full path.

## Combining commands

**Combining Commands:**

In the previous demo, we covered how to chain commands using the following:

>

```bash
ls > list.txt
ls >> list.txt
ls -1 | grep '*.txt'
mkdir dir; cd dir; touch file; Is -1
mkdir dir && cd dir && touch file && Is -I
```

Takes the output of the Is command and sends it into a new .txt file if it does not already exist.

Takes the output of the Is command and sends it into a .txt file. If .txt does not exist, it will be created.

"Pipes", or sends the output of one command and sends it as the input into the following commands.

Each command will run regardless of the outcome of the preceding command.

The next command is only run if the previous command was successful.

1. `$(find / -iname '*.txt' 2>/dev/null)`: Searches for all files with the extension `.txt` in the root directory (`/`) and its subdirectories. The `2>/dev/null` redirects any error messages to `/dev/null`, discarding them.

2. `file $(find / -iname '*.txt' 2>/dev/null)`: Runs the `file` command on the list of found files to display information about each file, such as its type.

3. `> ~/Desktop/text_files`: Redirects the output of the previous command to a file named `text_files` in the `Desktop` directory of the current user's home directory (`~/`).

4. `tail ~/Desktop/text_files`: Displays the last few lines of the `text_files` file, showing the content that was redirected to it.

## Debugging command lines

The command you provided performs the following actions:

1. `cat /etc/passwd`: Reads the contents of the `/etc/passwd` file, which contains information about user accounts on the system.

2. `|`: Pipes the output of the `cat` command (the contents of `/etc/passwd`) to the next command.

3. `grep sysadmin`: Filters the input to only include lines that contain the string "sysadmin". It searches for the occurrence of "sysadmin" in each line of the input.

4. `|`: Pipes the output of the `grep` command (lines containing "sysadmin") to the next command.
5. `awk -F ':' '{print $6}'`: Uses `awk` to process the input, specifying ":" as the field separator (`-F ':'`). It then extracts and prints the sixth field of each input line, which corresponds to the home directory of the "sysadmin" user.

- The command you provided is:

```bash
mkdir dir && cd dor && touch file && ls -l
```

This command performs the following actions:

1. `mkdir dir`: Creates a new directory named "dir" in the current working directory.

2. `&&`: The double ampersand is used to chain multiple commands together. It ensures that the next command is executed only if the previous command succeeds (returns a zero exit status).

3. `cd dor`: Attempts to change the current working directory to "dor". However, it seems there is a typo in the command, as it should be `cd dir` instead of `cd dor` to change to the newly created directory.

4. `touch file`: Creates a new file named "file" in the current working directory (which should be "dir" after correcting the previous command).

5. `ls -l`: Lists the contents of the current working directory in long format, displaying detailed information about files and directories.

So, after correcting the `cd dor` command to `cd dir`, the command sequence creates a directory named "dir", changes to that directory, creates a file named "file" inside it, and finally lists the contents of the "dir" directory using the `ls -l` command.

## Piping into head, tail, sort, sed and awk

1. `head`: The `head` command prints the first 10 lines of the output. By default, it reads from standard input, but you can also provide a file as an argument.

- Example:

```bash
cat file.txt | head
```

2. `tail`: The `tail` command prints the last 10 lines of the output. Like `head`, it can read from standard input or a file.

- Example:

```bash
cat file.txt | tail
```

3. `sort`: The `sort` command sorts the output alphabetically, either in ascending or descending order. It can be used with or without a file argument.

- Example:

```bash
cat file.txt | sort
```

4. `sed`: The `sed` command is a stream editor used for searching and replacing parts of the output based on specified patterns. It operates on a line-by-line basis.

- Example:

```bash
cat file.txt | sed 's/foo/bar/'
```

5. `awk`: The `awk` command is a versatile text-processing tool that allows you to manipulate and extract specific parts of the output. It operates on records and fields within those records.

- Example:

```bash
cat file.txt | awk '{print $1}'

```

## Aliases and ~/.bashrc

The command `alias lh='ls -lah'` creates an alias named "lh" that represents the command "ls -lah". This allows you to use the alias "lh" as a shorthand for running the "ls -lah" command.

This can be useful to create custom shortcuts or abbreviations for commonly used commands or command combinations. You can define aliases in your shell configuration file, such as ~/.bashrc or ~/.bash_profile, to make them available every time you start a new shell session.

The ~/.bashrc file is a configuration file used by the Bash (Bourne Again SHell) program in Unix-like operating systems. It is located in the user's home directory and is read by Bash when a new shell session is started.

The ~/.bashrc file contains various shell settings, environment variables, and aliases that customize the behavior of the Bash shell for a specific user. It allows users to define their own customizations and preferences, making it a convenient place to set up personalized configurations.

Some common use cases for the ~/.bashrc file include:

1. Setting environment variables: Users can define custom environment variables that will be available in their shell sessions. This can include adding directories to the $PATH variable or setting variables specific to their needs.

2. Creating aliases: Users can define aliases for frequently used commands, allowing them to create shortcuts or abbreviations for complex or lengthy commands.

3. Configuring the shell prompt: Users can customize the appearance and behavior of the shell prompt by modifying the PS1 variable in the ~/.bashrc file.

4. Defining shell functions: Users can define their own shell functions to automate repetitive tasks or create custom commands.

Whenever a new interactive shell session is started, the Bash shell reads and executes the commands in the ~/.bashrc file, applying the defined settings and configurations for that user's shell session.

It's important to note that any changes made to the ~/.bashrc file will only take effect in new shell sessions or when the file is sourced manually using the `source ~/.bashrc` command. Existing shell sessions will not automatically reflect the changes made to the file.

The command `nano ~/.bashrc` opens the file called ".bashrc" located in the user's home directory using the text editor called "nano". This command allows you to edit the contents of the .bashrc file.

After making the desired changes to the .bashrc file, you can save the modifications by pressing Ctrl+O (Write Out) and then Enter to confirm the filename. To exit the nano editor, you can press Ctrl+X.

The command `echo "alias lh='ls -lah'" >> ~/.bashrc && source ~/.bashrc` performs two operations:

1. `echo "alias lh='ls -lah'" >> ~/.bashrc`: This command appends the line `alias lh='ls -lah'` to the end of the `.bashrc` file in the user's home directory. The `alias` command creates a shortcut or alias named "lh" that is associated with the command "ls -lah". This alias allows you to run the command "ls -lah" by simply typing "lh" in the terminal.

2. `source ~/.bashrc`: This command sources or reloads the `.bashrc` file, applying any changes made to it. By running this command, the modifications made to the `.bashrc` file, including the newly added alias, take effect in the current shell session. This allows you to immediately use the "lh" alias without needing to open a new terminal session.

In the terminal, the command "ls -lah" is used to list files and directories in a directory with detailed information. Here's what each part of the command means:

- "ls": It stands for "list" and is a command used to display the contents of a directory.
- "-l": It is an option that tells the "ls" command to provide the long format output, which includes additional details about the files and directories.
- "-a": It is another option that instructs the "ls" command to show hidden files and directories as well. By default, the "ls" command does not display files and directories whose names start with a dot (.), which are considered hidden.
- "-h": This option is used to display file sizes in a more human-readable format, such as using units like "K" for kilobytes, "M" for megabytes, and so on.

So, when you run the "ls -lah" command in the terminal, it will list all files and directories in the current directory, including hidden files, with detailed information like permissions, owner, size, and the last modified timestamp. The file sizes will be displayed in a human-readable format.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [GNU Coreutils manual (ls, cp, mv, rm, chmod, chown)](https://www.gnu.org/software/coreutils/manual/)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [Filesystem Hierarchy Standard 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [Linux man pages (useradd, usermod, sudo, crontab, journalctl)](https://man7.org/linux/man-pages/)
