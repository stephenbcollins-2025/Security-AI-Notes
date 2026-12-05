---
title: "Security tools"
description: "What the common security tools do and when to reach for them."
---

# Security tools

What the common security tools do and when to reach for them.

## Security tools at a glance

Wireshark is a network analyzer that allows users to capture and analyze network traffic, including packet-level analysis of data.

Nmap is a network exploration and security auditing tool that can be used to discover hosts and services on a network, as well as identify potential vulnerabilities.

Nessus is a popular vulnerability scanner that can be used to identify potential vulnerabilities in a network or system.

Metasploit is a penetration testing framework that can be used to simulate attacks and test the effectiveness of security measures.

Burp Suite is a web application security testing tool that can be used to identify and exploit vulnerabilities in web applications.

SIEMS (Security Information and Event Management systems) are used to analyze security-related data in order to detect and respond to security incidents in real-time.

## More security tools

NMap is a network mapping tool used to discover hosts and services on a computer network, creating a "map" of the network.

Metasploit is a penetration testing framework used to simulate attacks on computer systems to identify security weaknesses and vulnerabilities.

OpenSSL is a cryptographic library used to secure communications over a computer network, such as encrypting web traffic.

Nessus is a vulnerability scanner used to identify potential security issues and vulnerabilities in a computer system or network.

W3af is a web application vulnerability scanner used to identify security weaknesses and vulnerabilities in web applications.

In the real world, companies or organizations that perform regular penetration testing may consider these factors when selecting a tool to use. They want to ensure that the tool they use is easy to use, cost-effective, and able to efficiently scan their system for vulnerabilities. Additionally, they want to be able to generate logs and reports that they can analyze to improve their security, and prioritize addressing the most critical vulnerabilities.

3. Ablity to Generate Logs and Reports: The tool should be able to generate logs and reports of its findings so that you can analyze the results and make improvements to your system.

4. Scan Vulnerabilities with Ease: The tool should be able to scan for vulnerabilities in your system with ease, without requiring a lot of manual configuration.

5. Categorize Based on Risk Level: The tool should be able to categorize the vulnerabilities it finds based on the level of risk they pose, so that you can prioritize which ones to address first.

`sort` and `uniq` are used to sort and remove duplicates from a file. `wc` is used to count the number of lines, words, and characters in a file. `head` and `tail` are used to display the first and last few lines of a file, respectively.

- `sudo su root`: This command is used to gain root privileges and have full control over the system.
- `sudo su sysadmin`: This command is used to switch back to the sysadmin user after exiting from the root user.
- `cat > (file name)`: This command is used to create a new file and write content to it.
- `echo "comment"`: This command is used to display a comment on the command line.
- `>`: This symbol is used to redirect the output of a command to a file.
- `>>`: This symbol is used to append the output of a command to a file. Add to the end without overwriting
- `ctrl z`: This command is used to exit a text editor like `cat` or `nano`.
- `nano (file)`: This command is used to open and edit a text file in a terminal.
- `touch directory/name (sample/file)`: This command is used to create an empty file without changing directories.

- swapon and swapoff: These commands are used to enable and disable swap space, which is a portion of the hard drive used as virtual memory when the physical memory (RAM) is full.
- fsck: This command checks the file system for errors and attempts to fix them.
- df: This command displays the amount of disk space used and available in each mounted file system.
- du: This command shows the disk usage of directories and files in a file system.
- mknod: This command creates a device file node.
- In: This command creates a symbolic link to a file or directory for reference.
- chgrp: This command changes the group of a file or directory.
- tar: This command creates an archive file (usually compressed) that contains other files and directories.
- gzip, bzip2: These commands compress files and reduce their size.
- unzip, ungzip, bunzip2: These commands uncompress files that were compressed with gzip or bzip2.
- findmnt: This command displays information about mounted file systems.
- mount and umount: These commands are used to mount and unmount file systems from a directory in the file system hierarchy.

- `du -h`: displays the disk usage in human-readable format, which is helpful for quickly identifying large files or directories taking up space on a system.
- `free`: displays the memory usage of a system, which is helpful for monitoring system performance and identifying memory-related issues.
- `top`: displays real-time information about system processes, including their resource usage, which is useful for identifying resource-intensive processes and troubleshooting performance issues.
- `htop`: is similar to `top`, but provides a more user-friendly interface for displaying process information.
- `ps`: displays process information for a system, including the process ID (PID), name, and resource usage.
- `kill`: terminates a process based on its PID.
- `grep`: searches for a string or pattern within a file, which is helpful for finding specific information in log files or configuration files.
- `sort`: sorts the contents of a file alphabetically or numerically, which is useful for organizing and analyzing data.
- `uniq`: displays only unique lines in a file, which is helpful for identifying duplicate entries in log files or other data.
- `head`: displays the first few lines of a file, which is useful for quickly reviewing the contents of a file.
- `tail`: displays the last few lines of a file, which is useful for monitoring log files or other continuously updated data.
- `man`: displays the manual page for a command, which provides detailed information on its usage and options.
- `info`: displays the info page for a command, which is similar to a manual page but may provide additional information or links to related topics.
- `help`: displays help for a command, which typically provides a brief overview of its usage and options.

## SIEM, GRC and other concepts

A zip bomb is a type of malicious file that is designed to crash or render useless the system it is opened on.

Splunk is a software tool used for searching, monitoring, and analyzing large amounts of data.

"Files that don't exist" refers to a security technique that creates fake files and directories to deceive potential attackers.

SEIM (Security Information and Event Management) is a system that collects and analyzes security-related data from various sources to detect and respond to security threats.

GRC (Governance, Risk, and Compliance) framework refers to a set of processes and practices that help organizations manage their IT-related risks and compliance with regulations.

Policy refers to a set of rules and guidelines that define acceptable behavior and practices in an organization.

Data manipulation refers to the process of modifying or changing data to achieve a desired outcome.

URL shorteners are services that can shorten long web addresses to make them easier to share.

Hacking is PEOPLE companies have been hacked or will be hacked

AUTHENTICATION =/= AUTHORIZATION. Those are easy terms to conflate or synonymize, but they are not the same

## Pwn Phone

The Pwn Phone is a penetration testing device developed by Pwnie Express. It is a modified Android smartphone that runs a custom version of Kali Linux, a Linux distribution designed for penetration testing. The Pwn Phone comes with a variety of tools that can be used to test the security of networks and devices. These tools include network scanners, packet sniffers, and exploit frameworks. The Pwn Phone can also be used to perform social engineering attacks.

Overall, the Pwn Phone is a powerful tool that can be used to improve the security of your networks and devices. However, it is important to use it responsibly and to take steps to secure it.

## Git commands

**Commands:**

1. `init`: Create a new Git repository.
2. `clone`: Clone a repository into a new directory.
3. `add`: Add files to the index.
4. `commit`: Record changes to the repository.
5. `push`: Update remote branches with local changes.
6. `pull`: Fetch and merge changes from a remote repository.
7. `fetch`: Download objects and refs from a remote repository.
8. `branch`: List, create, or delete branches.
9. `checkout`: Switch branches or restore working tree files.
10. `merge`: Join two or more development histories together.
11. `rebase`: Forward-port local commits to the updated upstream head.
12. `tag`: Create, list, delete, or verify a tag object signed with GPG.
13. `log`: Show commit logs.
14. `status`: Show the working tree status.
15. `reset`: Reset current HEAD to the specified state.
16. `rm`: Remove files from the working tree and from Git.
17. `mv`: Move or rename a file, directory, or symlink.
18. `blame`: Show what revision and author last modified each line of a file.
19. `diff`: Show changes between commits, commit and working tree, etc.
20. `show`: Show various types of objects.

- **Options:**
1. `--help`: Display help information about the command.
2. `--version`: Display the version of Git.
3. `-m`: Specify a commit message.
4. `-f`: Force an update.
5. `-a`: Add changes from all tracked files.
6. `--amend`: Amend the last commit with new changes.
7. `--no-verify`: Bypass pre-commit and commit-msg hooks.
8. `--no-edit`: Use the previous commit message without editing.
9. `-b`: Create a new branch and switch to it.
10. `-u`: Set up tracking information for the current branch.
11. `-v`: Show the commit message and diff in the editor.
12. `-p`: Interactively select hunks to stage.
13. `--all`: Push all branches to the remote repository.
14. `--force`: Replace the remote branch with the local branch.
15. `--tags`: Push tags to the remote repository.
16. `--no-tags`: Do not push tags to the remote repository.
17. `--delete`: Delete a branch.
18. `--merged`: Only show branches merged into the specified branch.
19. `--no-merged`: Only show branches not merged into the specified branch.
20. `--ours`: Resolve conflicts by keeping our changes.
21. `--theirs`: Resolve conflicts by keeping their changes.
22. `--onto`: Limit the scope of the rebase operation.
23. `--signoff`: Add a Signed-off-by line at the end of the commit message.
24. `--no-signoff`: Do not add a Signed-off-by line at the end of the commit message.
25. `--color`: Use color for output.
- **Arguments:**
1. `<file>`: Add, remove, or modify a file.
2. `<branch>`: Name of the branch to switch to or create.
3. `<commit>`: SHA-1 hash or branch name of the commit to reference.
4. `<remote>`: Name of the remote repository to push or fetch from.
5. `<tag>`: Name of the tag to create or delete.
6. `<pattern>`: Limit the log output to commits that match the specified pattern.

| Command | What it does | Example |
|---|---|---|
| `stash` | Stash changes in a dirty working directory away | `git stash` |
| `cherry-pick` | Apply the changes introduced by some existing commits | `git cherry-pick abc123` |
| `config` | Get and set repository or global options | `git config --global user.name "John Doe"` |
| `grep` | Print lines matching a pattern | `git grep "TODO"` |
| `clean` | Remove untracked files from the working tree | `git clean -f` |
| `fsck` | Verifies the connectivity and validity of the objects in the database | `git fsck` |
| `reflog` | Show a log of changes to refs | `git reflog` |
| `bisect` | Find the commit that introduced a bug by binary search | `git bisect start` |
| `am` | Apply a series of patches from a mailbox | `git am patch.mbox` |
| `fmt-merge-msg` | Produce a merge commit message | `git fmt-merge-msg` |
| `merge-base` | Find as good common ancestors as possible for a merge | `git merge-base HEAD master` |
| `merge-file` | Run a three-way file merge | `git merge-file file.txt file.txt.orig file.txt` |

## Capturing traffic with tcpdump

`tcpdump` captures packets from a network interface. A common mistake is typing `-1` (the number one) instead of `-i` (interface):

```bash
tcpdump -1 enp0s3 port 443 -v sniffysnif     # wrong
```

The corrected command captures HTTPS traffic on `enp0s3` and saves it to a file you can open in Wireshark:

```bash
sudo tcpdump -i enp0s3 port 443 -v -w sniffysnif.pcap
```

| Option | What it does |
|---|---|
| `-i enp0s3` | Capture on interface `enp0s3`. List interfaces with `tcpdump -D` or `ip link` |
| `port 443` | Only keep packets to or from port 443 (HTTPS) |
| `-v` | Verbose output |
| `-w file.pcap` | Write raw packets to a file instead of printing them |
| `-c 100` | Stop after 100 packets |
| `-nn` | Don't resolve hostnames or port names, which is faster |

Read a saved capture with `tcpdump -r sniffysnif.pcap`. Only capture traffic on networks you own or are authorized to monitor.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [Wireshark documentation](https://www.wireshark.org/docs/)
- [Nmap reference guide](https://nmap.org/book/man.html)
- [tcpdump manual page](https://www.tcpdump.org/manpages/tcpdump.1.html)
- [Metasploit documentation](https://docs.metasploit.com/)
- [PortSwigger: Burp Suite documentation](https://portswigger.net/burp/documentation)
- [Splunk documentation](https://docs.splunk.com/)
- [Git reference manual](https://git-scm.com/docs)
