---
title: "Cryptography and passwords"
description: "Encryption, hashing, salting, password attacks and how to audit password strength."
---

# Cryptography and passwords

Encryption, hashing, salting, password attacks and how to audit password strength.

## Symmetric and asymmetric encryption

Symmetric encryption and asymmetric encryption are two different methods of encrypting data.

Symmetric encryption, also known as shared-secret encryption, uses the same key for both encryption and decryption. This means that the same key is used to scramble the data into an unreadable format and unscramble it back into its original form. This type of encryption is often used for encrypting data that needs to be transmitted over a network, such as credit card information in online transactions.

Asymmetric encryption, also known as public-key encryption, uses two different keys: one for encryption and one for decryption. The encryption key is widely distributed, while the decryption key is kept secret. When someone wants to send a message to a recipient, they use the recipient's public key to encrypt the message. The recipient then uses their private key to decrypt the message. This type of encryption is often used for secure email communication.

Real-world examples of symmetric encryption include the Advanced Encryption Standard (AES) algorithm used by many online services to encrypt user data, while examples of asymmetric encryption include the RSA algorithm used for secure email communication.

## Password attacks and defenses

1. MFA / Forced Reset / Limit Attempts: Multi-factor authentication (MFA) is a security measure that requires users to provide two or more forms of authentication to access their accounts.
2. forced reset involves requiring users to change their passwords at regular intervals to prevent attackers from accessing their accounts for an extended period of time.
3. Password Spraying: This type of attack involves trying the same password on many different accounts to avoid being locked out or having to solve a CAPTCHA or MFA challenge. This can be effective if the attacker has a list of usernames and can try the same password on all of them.
4. Offline Attack: An offline attack involves attempting to obtain passwords from a captured database or packet scan.
5. Online Attack: An online attack can be done through web or wifi attacks, which exploit vulnerabilities in the software or hardware used by the system.

6.

7. Plaintext/Unencrypted: Plaintext or unencrypted passwords are passwords that are not protected by encryption.

8.

9. Brute Force: Brute force attacks involve attempting all possible password combinations until the correct one is found.

## Salting passwords

Cryptographic salts are a way to protect passwords from being hacked by attackers who use precomputed values of commonly used hash passwords. Salts add random data to a password before it is hashed, which reduces the power of an attack that uses rainbow tables to crack passwords.

- CARD CLONING - RFID:  This type of attack can occur when a criminal uses an RFID scanner to capture the information from someone's credit card as they walk by.
- SKIMMING - CARD READERS USED TO CLONE CODE / ATMs: This is similar to card cloning, but instead of using an RFID scanner, criminals use a skimming device
- Collision Attack: This is an attack on a cryptographic hash function where an attacker tries to find two different inputs that produce the same hash output. This can compromise the integrity of the hash function and can be used to bypass security mechanisms.
- Downgrade Attack: This type of attack happens when a protocol or system is downgraded from a higher mode or version to a lower-quality mode or lower version.
- Padding Oracle Attack: This is a type of attack that takes advantage of a vulnerability in a cryptographic protocol that allows an attacker to decrypt ciphertext without knowledge of the encryption key. It involves exploiting the way padding is handled in the protocol to reveal the plaintext.
- TLS (Transport Layer Security): This is a protocol used to provide secure communication over the internet. It is commonly used to encrypt data between web browsers and servers, and to secure email communication.

## Hashing and password cracking

When a user tries to log in to a system, the password they submit is hashed using a cryptographic function, and the resulting hash is compared to the hash stored in the system's "etc/shadow" file. If the two hashes match, the user is granted access to the system.

A hash is a type of function that converts data into a seemingly random and unique string of characters. Password cracking tools cannot reverse a hashed password to reveal the original password. Instead, these tools use a wordlist or dictionary of potential passwords and generate hashes for each password in the list. This approach to password cracking is called a brute force attack, and it can be effective if the password is weak or easy to guess.

Password cracking is the process of trying to guess or crack a password that has been encrypted or hashed for security purposes. Modern password cracking software uses a list of known password hashes as input, and then tries to guess the corresponding password by hashing different combinations of characters and comparing the resulting hash to the input list.

One popular password cracking software is called John the Ripper, which uses this technique to crack many different types of password hashes.

https://www.security.org/how-secure-is-my-password/

## Password length and John the Ripper

Hashing is a cryptographic function that takes data as input and translates it to a string of different, random-looking data. The output of a hash function is always the same for the same input, which means that when a password is entered into the system, it is always hashed the same way.

The hashed password is then stored in the /etc/shadow file, and when a user logs in with their password, the hash of the password they entered is compared with the hash stored in the /etc/shadow file. If they match, the user is logged in.

The importance of password length is illustrated by the fact that longer passwords with more random characters take much longer to crack than shorter passwords with less randomness.

For example, a password consisting of eight identical characters like "jjjjjjjj" can be cracked instantly, while a password consisting of 12 identical characters like "jjjjjjjjjjjj" would take four weeks to crack, and a password consisting of 16 identical characters like "jjjjjjjjjjjjjjjj" would take 35,000 years to crack.

On the other hand, a password with seven random characters like "b4Ei@2!" can be cracked in just seven minutes, while a password with eight random characters like "Jng0i$7w" would take nine hours to crack. A password with 10 random characters like "534Yc8@CmF" would take six years to crack, and a password with 12 random characters like "*%uDiH2^T2n4" would take 34,000 years to crack. Therefore, it is important to use long and complex passwords that are difficult to guess or crack. Additionally, using a combination of upper and lowercase letters, numbers, and special characters can make passwords even more secure.

To use John the Ripper for password cracking, you need to follow two steps. The first step is to create a hashlist file that contains the password hashes you are trying to crack. Each line in the hashlist file should contain the username and the corresponding password hash in a specific format, like "username:hash". You can also extract a password hash from the /etc/shadow file.

The second step is to run John the Ripper with the hashlist file as input. You can also provide a wordlist file to speed up the cracking process. If the password is in the wordlist, it will be cracked quickly. However, if the password is not in the wordlist, it may take a long time to crack. The cracking process can take a long time, especially on large files.

You can check the passwords that have already been cracked by running the command "john --show <hashlist>". John the Ripper is a popular tool for password cracking because it can handle a wide variety of hash types.

## Auditing passwords with unshadow

The command "sudo apt install auditd -y" installs the auditd package on a Debian-based Linux system using the APT package manager. The "sudo" command is used to run the installation with administrative privileges, while "apt" is the command-line tool used to manage packages in Debian-based Linux distributions. The "install" argument specifies that we want to install a new package, "auditd" in this case. The "-y" option is used to automatically answer "yes" to any prompts that may appear during the installation process, allowing for a non-interactive installation. The auditd package is a daemon that provides a comprehensive auditing system for monitoring security-related events on a Linux system.

The command "unshadow /etc/passwd /etc/shadow" is used to combine the user information stored in the "/etc/passwd" file and the password hashes stored in the "/etc/shadow" file into a single file for password cracking purposes.

The "/etc/passwd" file contains basic information about each user account on the system, such as the username, user ID (UID), group ID (GID), home directory, and shell. The "/etc/shadow" file, on the other hand, contains encrypted password hashes for each user account.

By combining these two files using the "unshadow" command, the password hashes can be extracted and used with password cracking tools like John the Ripper or Hashcat to attempt to crack the passwords.

## Auditing passwords with John the Ripper

To audit passwords using john, follow these steps:

1. Install the john the ripper password cracking tool on your system using the appropriate package manager for your distribution.

```bash
sudo apt-get install john
```

2. Create a password file containing the passwords you want to audit. This file can be a copy of the /etc/shadow file, which stores the password hashes for all user accounts on the system.

```bash
sudo cp /etc/shadow /path/to/password/file
```

3. Use john to audit the password file.

```bash
sudo john /path/to/password/file
```

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [FIPS 197, Advanced Encryption Standard (AES)](https://csrc.nist.gov/pubs/fips/197/final)
- [NIST SP 800-175B Rev. 1, Guideline for Using Cryptographic Standards](https://csrc.nist.gov/pubs/sp/800/175/b/r1/final)
- [NIST SP 800-63B, Digital Identity Guidelines: Authentication](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [John the Ripper documentation (Openwall)](https://www.openwall.com/john/doc/)
