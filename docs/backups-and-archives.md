---
title: "Backups and archives"
description: "tar, gzip, backup strategies and how attackers abuse tar wildcards."
---

# Backups and archives

tar, gzip, backup strategies and how attackers abuse tar wildcards.

## Archiving with tar and gzip

Tar (short for tape archive) is a utility used to create a single archive file that contains multiple files and directories. It is often used to create backups, distribute software packages, and transfer large amounts of data. Tar does not compress files, but it can be used in conjunction with compression utilities like gzip or bzip2 to compress the archive file.

Gzip is a compression tool used to compress a single file. It reduces the file size by compressing the data using the Lempel-Ziv algorithm.

tar and gzip can be used together to create compressed archives.

- A backup is an archive used specifically to preserve information in the event of data loss.
- Archives created with tar are called tarballs and use the extension .tar.
- The file size of a tarball, in bytes, is equal to the sum of the file sizes of each of the files it contains. This is important, because it means that each and every tar backup of a hard drive takes up the same amount of space as all the files on the drive.

For example to create a full backup of all the log files in /var/log directory using the tar command as follows:

    - sudo tar cvf hurricane-backup-10-11-2018.tar /var/log

We can break down the command using the general syntax of the command as displayed below:

    - tar [option(s)] [archive_name] [objects_to_archive]
        - sudo: since /var/log are system files, we'll need administrator rights in order to make a back up of them. It would compromise our security if anyone in the company was able to make backups of our system files.
        - tar is the Linux command. We will always begin our backups with tar.
        - c , v, and f are short form options.
        - c  stands for create. We will always need this option when creating an archive.
        - v  stands for verbose. While not necessary to used when creating an archive, this option displays details about the results of running the tar command.
            - It is a best practice to use this option to validate for errors. For example, that the file permissions and file sizes and file dates are archived properly.
        - f stands for use this archive file. It is followed by the title of the archive. It also be written as --file=archive_name. This option must be present when creating an archive.
        - hurricane-backup-10-11-2018.tar is the archive_name and indicates the title given to our archive. Note the .tar file extension.
        - /var/log are the objects to archive, indicating the files or directories we want to back up.

`tar` is a command-line utility used for creating and manipulating archives, commonly used in Unix-based systems. Here are some common options used with `tar`:

- `c`: Create a new archive
- `x`: Extract files from an archive
- `t`: List the contents of an archive
- `r`: Append files to an archive
- `u`: Only append files to an archive that are newer than the archive's contents
- `f`: Use a specified filename instead of the default tape device
- `v`: Verbosely list the files being processed
- `z`: Filter the archive through gzip compression
- `j`: Filter the archive through bzip2 compression
- `p`: Preserve file permissions and ownership when extracting
- `C`: Change to a specified directory before processing the archive

- `-P`: allows absolute pathnames to be archived

- Some examples of `tar` usage:

To create a new tar archive of files:

```bash
tar -cvf archive.tar file1 file2 file3
```

To extract files from a tar archive:

```bash
tar -xvf archive.tar
```

To extract files from a tar archive with gzip compression:

```bash
tar -xzvf archive.tar.gz
```

To extract files from a tar archive with bzip2 compression:

```bash
tar -xjvf archive.tar.bz2
```

In the `tar` command, the `-W` or `--verify` option is used to verify the archive after it is created. When you specify the `-W` option, `tar` will read the archive file and compare the checksums of the files in the archive with the actual files on the disk to ensure that the archive was created correctly and that the files were not corrupted during the archiving process. This option can be useful for ensuring that your archives are reliable and have not been corrupted, especially when transferring them to other systems or backing them up.

**Arguments:**

- `file(s)`: specifies the file(s) to be archived or extracted
- `directory`: specifies the directory to be archived or extracted

- Example usage:
- Create a compressed tar archive of a directory: `tar -czvf archive.tar.gz directory/`
- Extract files from a compressed tar archive: `tar -xzvf archive.tar.gz`
- Create an uncompressed tar archive of multiple files: `tar -cvf archive.tar file1.txt file2.txt`
- Extract a single file from an uncompressed tar archive: `tar -xvf archive.tar file1.txt`

## Full, incremental and differential backups

Full, incremental, and differential backups are different backup strategies that determine how much data is backed up and how often backups are performed.

A full backup involves copying all data from the source system to the backup location. This backup strategy is the most comprehensive as it captures all data and is useful when the backup frequency is low or when a system needs to be fully restored. Full backups typically take longer to perform and require more storage space than incremental or differential backups.

Incremental backups only backup data that has changed since the last backup. This backup strategy is faster and requires less storage space than full backups. Incremental backups are usually performed daily, and each incremental backup captures the changes since the last backup. To restore the data, you need to first restore the last full backup and then restore each incremental backup.

Differential backups are similar to incremental backups, but they backup all changes made since the last full backup, rather than the last backup. This backup strategy requires less storage space than full backups but more than incremental backups. Differential backups are usually performed daily, and each differential backup captures the changes made since the last full backup. To restore the data, you need to first restore the last full backup and then restore the last differential backup.

Each backup strategy has its pros and cons. Full backups offer complete data protection but take longer to perform, while incremental and differential backups are faster but require more management effort to restore data. The choice of backup strategy will depend on the needs of the organization, including how frequently data changes and how much storage space is available.

## gzip in depth

Gzip is a widely used file compression utility in Linux and Unix systems. It is used to compress files to save disk space and transfer files over the internet faster. Gzip uses the DEFLATE algorithm to compress files.

- `-c`: Writes the compressed output to the standard output without modifying the source file.
- `-d`: Decompresses the compressed file. It can also be used with the `gunzip` command.
- `-f`: Forces compression even if the output file already exists.
- `-r`: Compresses files in a directory recursively.
- `-t`: Tests the integrity of the compressed file.
- `-v`: Verbose mode, prints the name of the compressed file and the compression ratio.
- `-9`: The highest compression level, also known as "best compression". It provides the smallest file size but takes the longest time to compress.

- Example usage:
- To compress a file and keep the original file:

```bash
gzip file.txt
```

- To compress a file and write the compressed output to a different file:

```bash
gzip -c file.txt > file.gz
```

- To decompress a file:

```bash
gzip -d file.gz
```

- To compress files in a directory recursively:

```bash
gzip -r directory
```

Compressing archives with gzip gzip is a command used to create a compressed tar archive, indicated with a tar.gz extension.

    - gzip compression is useful when disk space is an issue.
    - Additionally, moving smaller files sizes uses less bandwidth, making transfer times faster.

Run the following command to compress the archive with a .gz extension.

    - gzip 2018-10-12-hurricane-backup.tar gunzip will unzip an archive and remove the .gz extension, restoring the archive back to its original state as revealed in the image below. Run the following command:
    - gunzip 2018-10-12-hurricane-backup.tar

https://www.gnu.org/software/tar/manual/html_section/tar_84.html#SEC176

## tar diagnostics, listing and restoring

When working with the `tar` command, it's important to pay attention to the diagnostic and exit status messages to ensure that the operation was successful and to troubleshoot any errors that may arise.

The diagnostic messages provide information about the progress of the operation, such as the files that are being archived or extracted, the size of the archive, and any warnings or errors that occur during the process.

The exit status is a numerical code that indicates whether the operation was successful or not. A status of 0 indicates success, while any other code indicates an error. You can view the exit status of the most recently executed `tar` command by running the command `echo $?`.

To ensure that you are paying attention to the diagnostic and exit status of `tar`, you can use the `-v` (verbose) option to print diagnostic messages to the terminal, and the `--checkpoint` option to display periodic progress messages. Additionally, you can use the `--totals` option to display a summary of the total number of files and bytes processed.

If you encounter any errors during the operation, you can use the `-x` (extract) option along with the `-v` and `--checkpoint` options to troubleshoot the issue. This will print detailed diagnostic messages to the terminal, and display progress messages as the files are extracted. You can also check the exit status to determine the cause of the error.

1. Open a terminal window. We'll now take a look into the directory that contains the tar file of the hospital's latest full backup.
    - Run cd ~/Documents/epscript/treatments/backup/
    - Run ls -l 10May2019-235536-0700.tar

Note that the date and time on the archive indicate that this backup was created the night before the attack.

2. Run the following command to list the files in the archive:
    - tar tvvf 10May2019-235536-0700.tar | less

    - Syntax breakdown:
    - t: lists the contents of an archive.
    - vv: displays the full file specifications.
    - f: specifies the archive file to use.
    - 10May2019-235536-0700.tar: the archive name.
    - | less: pipes the output of the command in pages to the terminal screen. The command displays the file permissions, size, and date/time information.

    1. We need to extract the email files from the archive and place them in a new directory.
        - Create a new directory to hold the restored email files:
            - mkdir restored_emails
    - Extract the email files from the archive:
        - tar xvvf 10May2019-235536-0700.tar -C restored_emails --wildcards "*.csv"
    - Syntax breakdown:
        - x: extracts and writes the files to disk.
        - vv: displays the full file specification.
        - f: specifies the archive file to use.
        - 10May2019-235536-0700.tar: the archive file.
        - -C restored_emails: the name of the directory where the .csv files will be placed.
        - --wildcards "*.csv": only extracts the files with the extension .csv.
    - Run the following command to display the restored emails:
        - ls -l restored_emails/backup/neurology/
    - The original directory structure (backup/neurology) is retained in the archive and now can be seen on disk.

Extracting files from a tar archive should be done with caution and that testing with the t option should be done first.

    - Files archived with leading (/) slash will be restored to their absolute locations.
    - Files that were archived without leading (/) slashes will be restored under the current directory.
    - Files extracted from an untrusted archive should be extracted into an empty directory.

## Incremental backups with snapshot files

Snapshot files have the extension .snar, standing for snapshot tar.

    - For example: emerg_backup.snar
    - The snapshot file in the current version of tar is a binary file. Read more about the format of snapshot files here.

    - How to create an incremental backup with the tar command:
    - The following commands require two new flags in addition to the ones they are already familiar with:
        - $ tar cvvWf emerg_back_sun.tar --listed-incremental=emerg_backup.snar --level=0 emergency
            - --listed-incremental=emerg_backup.snar: This option tells tar that the backup will be part of a series of incremental backups. It also specifies that information about files added, changed, or removed should be stored in a snapshot file called emerg_backup.snar.
            - --level=0: This option tells tar that this backup will be the very first backup in the series. In other words, this is the full backup and starting point that will be used as the basis for all later incremental backups.
            - It is also worth noting that this these options are spelled out and preceded by --. This format is called the long form. Incremental commands typically use this syntax.

## Wildcards and checkpoints

Using Wildcards with tar

We've used the wildcard character * before when creating an archive.

    - Rather than typing out each specific file that needs to be included in a full backup, sysadmins will use the wildcard option to indicate that they want to back up an entire directory.
    - While using the wildcard is not necessary, it is common practice among system administrators.

For example, if we have a directory called Documents that contains the nine files listed below, we can run the following command to create an archive that contains all of them, without having to type the name of each individual file.

    - Note the following steps:
        - cd ~/Documents/ExploitTar navigates to a folder that we want to archive.
        - ls: displays its contents f1   f10   f2   f3   f4   f5   f6   f7   f8   f9  'important docs'
        - tar cvf archive.tar ./*: archives all files in the current directory using an asterisk *, the wildcard character.
        - ls: again, displays the new archive.tar file: archive.tar   f10   f3   f5   f7   f9f1            f2    f4   f6   f8  'important docs'

A checkpoint is an action assigned to take place at a specific stage of a backup or restoration.

    - Including checkpoints in our back-up and restoration process is a best practice because it allows administrators to avoid serious issues, such as accidentally using up all of the space on the backup server, or slowing down the network—both of which can damage data availability.

When using checkpoints, we use two checkpoint commands. The first command indicates when the action will occur. The second command indicates what the action is.

    - --checkpoint=1000 and --checkpoint-action=du
        - --checkpoint=1000 indicates how often the checkpoint occurs. At every thousandth file, an action will take place.
        - --checkpoint-action=du indicates the action that will take place. du indicates that the action is to display how much disk space is left on the machine.
    - The general syntax of checkpoint commands:
        - --checkpoint=[n]
        - --checkpoint-action=[ACTION]

## How attackers abuse tar wildcards

The general process an attacker uses to exploit a system vulnerability:

    - Once attackers find a weakness in a system, they find ways to exploit it by changing existing code or uploading and running their own code, also known as arbitrary command execution, or ACE.
    - ACE vulnerabilities are extremely dangerous, because attackers can exploit them to accomplish almost anything. In particular, attackers often use them to achieve their primary goal of gaining root privileges on a system, which allows them to completely compromise the machine.
    - For our current example, attackers have discovered how to use the tar checkpoint option with a wildcard to plant malicious code on a system, which they can later run to gain full root privileges on the machine.

Using Checkpoints and Wildcards to Exploit a System

**How attackers can exploit tar:**

    - An attacker will gain access to the system by impersonating a normal user. This can happen if an attacker is, for example, able to get that user’s password.
        - But a normal user should typically be able to download and execute files from the internet.
        - An attacker can exploit this by downloading malicious files, which the attacker can execute to compromise the system.
    - Today, we’ll see how attackers can use wildpwn.py, a Python file they can simply download from the web, to exploit tar and gain root privileges.
        - Downloading and running wildpwn.py will plant malicious files in that normal user’s home directory.
        - Specifically, wildpwn.py will plant three malicious files on the system: one hidden malicious script, and two other files that are named so that they look like tar checkpoint commands.
    - When an unsuspecting administrator-who have often have root privileges-runs the tar command with the wildcard option to create an archive containing this directory, tar will execute this malicious script.
        - The script, in turn, will use the administrator’s root privileges to create malware on the system.
        - The attacker will later be able to use this malware to drop into a root shell, granting them full root access to the system.

        - Note the following about wildpwn.py:
    - When an attacker runs wildpwn.py, it creates three files. The attacker is able to create these files even if they only have normal user privileges. The files that are created are a malicious hidden script called .webscript and two files whose names appear like checkpoint commands.
    - The checkpoint files will look like this:
        - --checkpoint=1
        - --checkpoint-action=exec=sh .webscript
    - --checkpoint=1 tells tar to execute the checkpoint action after adding the first file to the archive. In other words, these checkpoint files will cause tar to execute the malicious .webscript almost immediately.
    - When an unsuspecting sysadmin runs tar, the system will mistakenly interpret the above filenames as checkpoint commands, and the checkpoint commands will cause tar to execute .webscript.
    - If an administrator runs this command with root privileges, the malicious .webscript will run with root privileges as well — meaning it can do anything to the system!
    - When .webscript is run with root privileges, it creates a malicious program that the attacker can use to open a root shell. It then creates a hidden directory, called .cache, and saves the malware to a hidden file in this directory, called .cachefile.
    - Leaving the final malware in a hidden directory called .cache, within a hidden file called .cachefile, is a very subtle and stealthy deployment method. The administrator will have no idea that the file has been created, and will not see either the .cache directory or the .cachefile unless they list all files with the -a flag.

The attacker cannot simply run .webscript on their own, because they don’t have root privileges. They must wait for the system administrator to run it in order to later impersonate them.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [GNU tar manual](https://www.gnu.org/software/tar/manual/)
- [GNU gzip manual](https://www.gnu.org/software/gzip/manual/)
- [MITRE ATT&CK](https://attack.mitre.org/)
