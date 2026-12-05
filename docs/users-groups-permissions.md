---
title: "Users, groups and permissions"
description: "Creating and auditing accounts, sudo, chmod and chown."
---

# Users, groups and permissions

Creating and auditing accounts, sudo, chmod and chown.

## Changing ownership with chown

chown [OPTION]... [OWNER][:[GROUP]] FILE...

## chmod examples

```bash
chmod examples with descriptions:
```

Change the permissions of a file to read-only for the owner:

```bash
chmod a-w file
```

This command will change the permissions of the file `file` to read-only for the owner. The stands for all, the `-w` stands for write, and the `file` is the name of the file.

Change the permissions of a directory to read-only for everyone:

```bash
chmod o-rwx directory
```

a in the command

This command will change the permissions of the directory `di rectory` to read-only for everyone. The `o` in the command stands for other, the `-r` stands for read, the `-w` stands for write, and the `-x` stands for execute.

Change the permissions of a file to read-write for the owner and group, and read-only for everyone else:

```bash
chmod u+rw,g+rw file
```

This command will change the permissions of the file `file` to read-write for the owner and group, and read-only for everyone else. The `u` in the command stands for owner, the `g` stands for group, the 'o' stands for other, the

`+` stands for add, the `r` stands for read, and the 'w' stands for write.

Change the permissions of a directory to read-write for the owner and group, and execute for everyone else:

```bash
chmod u+rwx,g+rwx,o+x directory
```

This command will change the permissions of the directory `di rectory` to read-write for the owner and group, and execute for everyone else. The `u` in the command stands for owner, the 'g `stands for group, the` o' stands for other, the `+` stands for add, the `r` stands for read, the 'w' stands for write, and the `x` stands for execute.

These are just a few of the many code examples that are available. For more information, please consult the documentation for your operating system.

## Creating and managing users and groups

To create and manage users and groups, you can use the following commands:

- useradd user_name to create a new user account
- passwd user_name to change the password for a user account
- groupadd group_name to create a new group
- usermod -a -G group_name user_name to add a user to a group
- groupmod -g group_id group_name to change the group ID for a group
- gpasswd -m user_name group_name to add a user to a group
- gpasswd -r user_name group_name to remove a user from a group
- To inspect and set file permissions for sensitive files on the system, you can use the following commands:
- ls -l to view the permissions for a file
- chmod mode file_name to change the permissions for a file
- To manage and monitor services on the system, including removing unused services, you can use the following commands:
- systemctl list-units to list all services on the system
- systemctl start service_name to start a service
- systemctl stop service_name to stop a service
- systemctl restart service_name to restart a service
- systemctl enable service_name to enable a service to start at boot
- systemctl disable service_name to disable a service from starting at boot
- systemctl mask service_name to prevent a service from being started or stopped
- systemctl unmask service_name to allow a service to be started or stopped
- To create and assign users for services, you can use the following commands:
- systemctl edit service_name to edit the service configuration file
- User=user_name to specify the user who will run the service
- Group=group_name to specify the group that the service will run as

## System, standard and root users

In Linux, users and groups are identified by a specific number known as a User ID (UID). The "id" command is used to display the UID, group ID (GID), and groups of a user. When Linux needs to identify a user, it uses their UID, not their username.

System users in Linux are assigned a UID that is less than 1000. These users are used to run services or programs that do not require user interaction, such as the "nobody" user. Standard users in Linux have a UID that is greater than 1000. These users are created by system administrators and are used for regular login and access to the system.

The root user in Linux always has the UID of 0. This user has complete control over the system and can perform any task or change any file on the system.

## Scenario: auditing users and groups

The below points describe a scenario where we are working with users and groups on a Linux system. Here is an explanation of each of the tasks and their real-world connections:

1. "groups" command: This command is used to display group information for a user. In the scenario, we use it to get group info for the user "mike". In the real world, this command can be used by system administrators to check which groups a user belongs to and to manage group permissions for files and directories.

2. "usermod" command: This command is used to modify user accounts on the system. In the scenario, we use it to lock Mike's account to prevent him from logging in. In the real world, this command can be used by system administrators to manage user accounts, such as changing passwords, modifying user details, and setting user account expiration dates.

3. "usermod" command: This command is used again to remove the user "mike" from the general group. In the real world, this command can be used to manage user group membership, which is important for granting users access to specific files and directories.

4. "deluser" command: This command is used to delete the user "mike" and remove his home directory. In the real world, this command can be used by system administrators to remove inactive or unnecessary user accounts from the system to improve system security and performance.

5. "delgroup" command: This command is used to delete the general group. In the real world, this command can be used to remove unnecessary groups from the system or to merge groups with similar permissions.

6. "adduser" command: This command is used to create the user "joseph". In the real world, this command can be used to create new user accounts on the system.

7. "addgroup" command: This command is used to create a developer group.
8. "usermod" command: This command is used to add the user "joseph" to the developer group.

The "adm" group in Linux stands for "Audit". It is used to grant users access to system audit logs, which record important events and activities on the system. This can help with troubleshooting issues or investigating security incidents.

The "adm" group may be used to grant audit access to a security or compliance team, allowing them to review system logs and identify any security incidents or policy violations. This can help with maintaining compliance with industry regulations or internal security policies. The users in the "adm" group would have access to the logs via the system's logging tools, which can be configured to provide real-time alerts or scheduled reports.

Steps and commands for the activity:

1. To create a new group for standard users:
    - Use the `addgroup` command to create a new group called `standard_users`.

```bash
sudo addgroup standard_users
```

2. To remove users from the sudo group:
    - Use the `gpasswd` command to remove the user `alice` from the sudo group.

```bash
sudo gpasswd -d alice sudo
```

    - Repeat this command for each user you want to remove from the sudo group.

3. To remove malicious users from the system:
    - Use the `deluser` command to remove the user `malicious_user1` and delete their home directory.

```bash
sudo deluser --remove-home malicious_user1
```

    - Repeat this command for each malicious user you want to remove from the system.

auditing the users and groups on the system, creating a new group, removing unauthorized users, and removing suspicious groups. The goal is to ensure that all users have the correct access and to remove any potential security risks.

1. To display your ID info, use the command: `id`. This will show you your user ID, group ID, and any additional groups you belong to.

2. To display the ID info for each user on the system, use the command: `cat /etc/passwd | cut -d ":" -f 1 | xargs -I {} id {}`. This will display the ID info for each user on the system. If you need to know the usernames, you can use the `cut` command to extract only the usernames from the `/etc/passwd` file.

3. To print the groups that you and the other users belong to, use the command: `groups`.

5. To remove any users from the system that should not be there, first make sure you have a copy of their home folder. Then use the command `userdel -r [username]` to remove the user and their home folder.

6. To verify that all non-admin users are part of the group developers, use the command `getent group developers`. If the developers group doesn't exist, create it with the command `groupadd developers`. To add a user to the developers group, use the command `usermod -aG developers [username]`. For example, to add the user "adam" to the developers group, use the command `usermod -aG developers adam`.

7. To ensure that the users adam, billy, sally, and max are only members of the developers group and their own groups, use the command `id [username]` to display the user's ID info, including their primary group. Document any groups other than this and remove them with the command `groupdel [groupname]`. For example, to remove the group "suspicious_group", use the command `groupdel suspicious_group`.

- How to audit users and groups on a Linux system:

1. **Check every user's UID and GID.**

To check a user's UID and GID, you can use the following command:

```bash
id username

2. **Make sure that only the sysadmin account is in the sudoers group.**

The sudoers group is a group of users who have administrative privileges on a Linux system. To make sure that only the sysadmin account is in the sudoers group, you can use the following command:

```

```bash
grep sysadmin /etc/group
```

```bash

The output of this command should be empty. If the output of the command contains the string `sysadmin`, then there is another user who is a member of the sudoers group. In this case, you should remove the user from the sudoers group.

3. **If you find a user that is part of the sudoers group, remove them from that group and document your findings.**

If you find a user who is part of the sudoers group, but they should not be, you should remove them from the group and document your findings. To remove a user from a group, you can use the following command:

```

```bash
usermod -G - username
```

```bash

For example, to remove the user `billy` from the sudoers group, you would use the following command:

```

```bash
usermod -G - billy
```

```bash

4. **Remove any users from the system that should not be there.**

If you find any users who should not be on the system, you should remove them. To remove a user from the system, you can use the following command:

```

```bash
deluser username
```

```bash

For example, to remove the user `sally` from the system, you would use the following command:

```

```bash
deluser sally
```

```bash

5. **Verify that all non-admin users are part of the group developers.**

If you find any non-admin users who are not part of the group developers, you should add them to the group. To add a user to a group, you can use the following command:

```

```bash
usermod -aG group username
```

```bash

For example, to add the user `adam` to the group developers, you would use the following command:

```

```bash
usermod -aG developers adam
```

```bash

6. **The users adam, billy, sally and max should only be members of the developers group and their own ("primary") groups. If you find any groups other than this, document and remove it.**

The users adam, billy, sally and max should only be members of the developers group and their own ("primary") groups. If you find any groups other than this, you should document the group and remove it. To remove a group, you can use the following command:

```

```bash
groupdel groupname
```

```bash

```

## usermod options

The usermod command in Linux is used to modify user account details. Here are the different options you can use with the usermod command:

-a, --append: This option is used to add a user to one or more supplementary groups. For example, if you want to add a user to the 'sudo' group to give them administrative privileges, you can use this option.

-c, --comment: This option allows you to change the comment associated with a user account. This comment is usually used to provide additional information about the user, such as their full name or job title.

-d, --home: This option is used to change the home directory associated with a user account. If you use the -m option along with this option, the contents of the user's current home directory will be moved to the new home directory.

-e, --expiredate: This option allows you to set an expiration date for a user account. After this date, the user will no longer be able to log in. This can be useful for temporary user accounts or for enforcing password changes on a regular basis.

-f, --inactive: This option allows you to set a time period after which a user account will be disabled if the user does not log in. This can be useful for cleaning up old, unused user accounts.

-g, --gid: This option is used to change the primary group associated with a user account. The primary group is used to determine the default group ownership for files created by the user.

-G, --groups: This option is used to add a user to one or more supplementary groups. Unlike the -a option, this option will remove the user from any groups that are not listed.

-l, --login: This option allows you to change the username associated with a user account. However, you will need to manually rename the user's home directory and mail spool to reflect the new username.

-L, --lock: This option is used to lock a user account by putting a '!' in front of the encrypted password. This effectively disables the password and prevents the user from logging in.

-m, --move-home: This option is used to move the contents of a user's home directory to a new location. This can be useful if you need to change the home directory for a user.

-o, --non-unique: This option allows you to set a non-unique user ID. This can be useful if you need to create multiple users with the same user ID.

The below points are options for the Linux command 'useradd', which is used to create a new user account on a Linux system. Here's a brief explanation of each option:

-M, --no-create-home: Does not create the user's home directory.

- -n, --no-user-group: Does not create a group with the same name as the user.
- -p, --password PASSWORD: Sets the encrypted password for the user account (not recommended because it is visible to other users).
- -R, --root CHROOT_DIR: Applies changes to the user account within a specific directory.
- -s, --shell SHELL: Specifies the login shell for the user account.
- -u, --uid UID: Sets the numerical value for the user account's ID.
- -U, --unlock: Unlocks a user's password.
- -v, --add-subuids FIRST-LAST: Adds subordinate uids to the user's account.
- -V, --del-subuids FIRST-LAST: Removes subordinate uids from the user's account.
- -w, --add-subgids FIRST-LAST: Adds subordinate gids to the user's account.
- -W, --del-subgids FIRST-LAST: Removes subordinate gids from the user's account.
- -Z, --selinux-user SEUSER: Sets the SELinux user for the user's login.

## id, groups and user management commands

The id command is a command-line tool that is used to display information about users and groups on a Linux system. It can be used to display the user ID (UID), group ID (GID), and other information about a user or group.

The UID is a unique identifier for each user on a Linux system. It is used to identify the user to the operating system and to other users. The UID is also used to determine the permissions that a user has on files and directories.

The GID is a unique identifier for each group on a Linux system. Groups are used to group users together so that they can share files and directories. The GID is also used to determine the permissions that a group has on files and directories.

System users are users that are created by the operating system. They are used to perform tasks that are necessary for the operating system to function. System users typically have a UID that is less than 1000.

Standard users are users that are created by system administrators. They are used by regular users to perform tasks on the system. Standard users typically have a UID that is greater than 1000.

The root user is a special user that has all permissions on the system. The root user is typically used by system administrators to perform tasks that require elevated privileges. The root user always has a UID of 0.

**groups**

The groups command is used to display the groups that a user is a member of. For example, to see the groups that the user mike is a member of, you would use the following command:

```bash
groups mike
```

**usermod**

The usermod command is used to modify the properties of a user account. For example, to lock the user mike's account, you would use the following command:

```bash
usermod -L mike
```

To remove the user mike from the general group, you would use the following command:

```bash
usermod -G - mike
```

**deluser**

The deluser command is used to delete a user account. For example, to delete the user mike's account, you would use the following command:

```bash
deluser mike
```

**delgroup**

The delgroup command is used to delete a group. For example, to delete the general group, you would use the following command:

```bash
delgroup general
```

**adduser**

The adduser command is used to create a new user account. For example, to create a new user account named joseph, you would use the following command:

```bash
adduser joseph
```

**addgroup**

The addgroup command is used to create a new group. For example, to create a new group named developer, you would use the following command:

```bash
addgroup developer
```

**usermod**

The usermod command can also be used to add a user to a group. For example, to add the user joseph to the developer group, you would use the following command:

```bash
usermod -aG developer joseph
```

**Sudo**

Sudo is a command that allows users to run commands as root, without having to know the root password. This is useful for system administrators and other users who need to perform administrative tasks on a Linux system.

To use sudo, you need to be a member of the sudo group. You can add yourself to the sudo group using the following command:

```bash
usermod -aG sudo your_username
```

Once you are a member of the sudo group, you can run sudo commands by prepending them with the sudo keyword. For example, to reboot the system, you would use the following command:

```bash
sudo reboot
```

**Adm**

The adm group is a special group that has permissions to view the system logs. This is useful for system administrators and other users who need to monitor the system for security and performance issues.

To be added to the adm group, you need to be a member of the sudo group. Once you are a member of both groups, you can view the system logs using the following command:

```bash
less /var/log/syslog
```

**Removing users from the sudo group**

The sudo group is a group of users who have administrative privileges. By removing users from the sudo group, you can help to reduce the risk of unauthorized access to the system.

To remove a user from the sudo group, you can use the following command:

```bash
usermod -G - username
```

**Removing malicious users**

If you find any malicious users on your system, you should remove them immediately. This can be done using the following command:

```bash
deluser username
```

**Commands step by step**

## Worked example: cleaning up groups

Let's say you have a system with the following users:

* `admin`: This user is the system administrator.
* `user1`: This user is a standard user.
* `user2`: This user is a malicious user.

To audit the users and groups on this system, you would use the following commands:

```bash
groups
```

This command would display the groups that each user is a member of. In this case, the output would be:

```bash
admin: admin sudo
user1: user1
user2: user2
```

As you can see, the `admin` user is a member of the `admin` and `sudo` groups. The `user1` user is a member of the `user1` group. The `user2` user is a member of the `user2` group.

To create a new group for standard users, you would use the following command:

```bash
addgroup standard_users
```

This command would create a new group called `standard_users`.

To remove the `user2` user from the `sudo` group, you would use the following command:

```bash
usermod -G - user2
```

This command would remove the `user2` user from the `sudo` group.

To remove the `user2` user from the system entirely, you would use the following command:

```bash
deluser user2
```

This command would remove the `user2` user from the system.

By following these steps, you can audit users and groups on your system and remove malicious users.

## sudo, users and file permissions

To elevate privileges with sudo and su, follow these steps:

1. Make sure your user account is added to the sudo group.

```bash
sudo usermod -aG sudo username
```

2. Use the sudo command to execute commands as the root user.

```bash
sudo command
```

3. Use the su command to switch to the root user's shell.

```bash
su -
```

To create and manage users and groups, use the following commands:

1. To create a new user account, use the useradd command.

```bash
sudo useradd username
```

2. To create a new group, use the groupadd command.

```bash
sudo groupadd groupname
```

3. To add a user to a group, use the usermod command with the -aG option.

```bash
sudo usermod -aG groupname username
```

4. To remove a user from a group, use the gpasswd command.

```bash
sudo gpasswd -d username groupname
```

To inspect and set file permissions for sensitive files on the system, use the following commands:

1. To inspect file permissions, use the ls command with the -l option.

```bash
ls -l /path/to/file
```

2. To set file permissions, use the chmod command.

```bash
sudo chmod permissions /path/to/file
```

For example, to ensure that the /etc/shadow file can only be read and written by root, use the following command:

```bash
sudo chmod 0600 /etc/shadow
```

1. Download the roulette player data file for the week of March 10 from the course lab materials.

2. Download the employee dealer schedule file for the week of March 10 from the course lab materials.

3. Open the roulette player data file in a spreadsheet application such as Microsoft Excel or Google Sheets.

4. Filter the data to show only the roulette table and the dates of March 10, 12, and 15.

5. Analyze the data for any patterns or anomalies that may indicate cheating.

6. Save the filtered data as a new file for each date (e.g. "roulette player data 0310 filtered.xlsx").

7. Open the employee dealer schedule file in a PDF viewer such as Adobe Acrobat.

8. Analyze the schedule for any dealers working on the roulette table during the dates of March 10, 12, and 15.

9. Save the relevant schedule pages as separate files (e.g. "Dealer schedule 0310 roulette.pdf").

10. Compile all relevant evidence files into a folder for presentation to the prosecution.
