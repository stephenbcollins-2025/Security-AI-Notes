---
title: "Text processing: grep, sed and AWK"
description: "Searching and transforming text and logs from the command line."
---

# Text processing: grep, sed and AWK

Searching and transforming text and logs from the command line.

## AWK basics

AWK is for text processing tasks such as data extraction and reporting. It is a powerful tool that extensively uses strings, associative arrays, and regular expressions.

One common use of AWK is to print specific fields or columns from a file. The "$1" notation is used to reference the first field or column, "$2" for the second field, and so on. For example, the command "awk '{print $1}' file.txt" will print the first field of every line in the file "file.txt".

Another use of AWK is to filter or search for specific lines based on a pattern or condition. The command "awk '/foo/ {print}' file.txt" will print all lines in the file "file.txt" that contain the word "foo".

AWK also has built-in commands such as "BEGIN" and "END", which are blocks of code that are executed before the first record is processed and after the last record has been processed, respectively. This can be useful for tasks such as initializing variables or printing a summary at the end of a file.

## sed

Sed is a stream editor. A stream editor is a program that reads and writes text files line by line. Sed can be used to perform basic text transformations, such as search and replace, on a file. It can also be used to add, delete, or modify lines in a file.

Sed is a powerful tool that can be used for a variety of tasks, such as:

- Cleaning up text files
- Formatting text files
- Converting text files between different formats
- Encrypting and decrypting text files
- Generating reports

Sed is a command-line tool, which means that it is not a graphical user interface (GUI). To use sed, you need to know the commands that sed supports. Sed commands are simple and easy to learn, but they can be powerful when used together.

Here is a simple example of how to use sed to search and replace text in a file:

```bash
sed 's/old/new/g' file.txt
```

This command will search the file `file.txt` for the string `old` and replace it with the string `new`. The `g` flag tells sed to replace all instances of the string `old` , not just the first one.

Sed is a powerful tool that can be used for a variety of tasks. If you are working with text files, it is a good tool to know.

**More sed commands:**

| Command | What it does |
|---|---|
| `s/old/new/` | Replace the first occurrence of `old` with `new` on each line |
| `s/old/new/g` | Replace every occurrence of `old` with `new` |
| `c\new` | Change (replace) the current line with `new` |
| `d` | Delete the current line |
| `i\new` | Insert `new` as a line before the current line |
| `a\new` | Append `new` as a line after the current line |
| `n` | Read the next line into the pattern space |
| `p` | Print the pattern space |
| `w file` | Write the pattern space to `file` |
| `q` | Quit sed |

These are just a few of the many sed commands that are available. For more information, please consult the sed documentation.

**Basic steps for using sed:**

1. Open a terminal window.
2. Type the following command to start sed:

```bash
sed
```

3. Type the sed commands that you want to run.
4. Press `Enter` to execute the commands.

Here are some examples of sed commands:

To print the first line of a file:

```bash
sed -n '1p' file.txt
```

To print all the lines that contain the word "foo":

```bash
sed -n '/foo/p' file.txt
```

To replace all the occurrences of the word "bar" with the word "baz":

```bash
sed 's/bar/baz/g' file.txt
```

To delete all the lines that start with the word "spam":

```bash
sed '/spam/d' file.txt
```

## Isolating fields with AWK

Using AWK to isolate the time and username fields from a file:

```bash
awk -F' ' '{print $1, $3}' file.txt
```

This command will print the time and username fields from each line in the file, separated by a space. The `-F` option tells AWK to use the space character as the field separator. The `$1` and `$3` variables refer to the first and third fields, respectively.

For example, if the file `file.txt` contains the following lines:

```bash
2023-04-27 user1
```

2023-04-27 user2

2023-04-27 user3

Then, running the following command will print the following output:

```bash
2023-04-27 user1
```

2023-04-27 user2

2023-04-27 user3

## grep

These are command-line tools that are used to search for a specific pattern in a file or files. The basic syntax for using these tools is to specify the pattern to search for, followed by the name of the file or files to search in.

For example, suppose you have a text file called "mytext.txt" that contains the following lines:

The quick brown fox jumps over the lazy dog.

A watched pot never boils.

If you want to search for the word "fox" in the file, you can use the following command:

```bash
grep fox mytext.txt
```

There are several options you can use with grep to modify the search behavior. For example, the -i option can be used to ignore case when searching:

```bash
grep -i watched mytext.txt
```

This command will search for the word "watched" in the file "mytext.txt", ignoring case. The output would be:

```bash
A watched pot never boils.
```

The grep command is a command-line tool used for searching files for specific patterns or words. Its main options:

The first option is -m or --max-count. This option allows you to stop reading a file after a certain number of matching lines. For example, if you're searching a log file and you only want to see the first 10 lines that match a certain pattern, you can use the -m option followed by the number 10. This can be useful in situations where you're dealing with large files and you don't want to wait for the entire file to be searched.

The -o or --only-matching option is used to print only the matched parts of a line. This can be useful when you're searching for a specific pattern and you only want to see the part of the line that matches that pattern. For example, if you're searching for a specific IP address in a log file, you can use the -o option to only see the IP addresses that match your search.

The -q or --quiet option is used to suppress the output of the grep command. This can be useful in shell scripts when you don't want any output to be displayed on the screen. Instead, the command will exit immediately with a zero status if any match is found, even if an error was detected.

The -s or --no-messages option is used to suppress error messages about nonexistent or unreadable files. This can be useful in situations where you're searching for files in a directory and some of the files are inaccessible or don't exist.

The grep command also has several options for controlling the output of the command. The -b or --byte-offset option prints the byte offset within the input file before each line of output. The -H or --with-filename option prints the file name for each match, while the -h or --no-filename option suppresses the file name prefix. The --label option is used to display input coming from standard input as input coming from a specific file. The -n or --line-number option prefixes each line of output with the 1-based line number within its input file.

The -T or --initial-tab option makes sure that the first character of actual line content lies on a tab stop, so that the alignment of tabs looks normal. This is useful with options that prefix their output to the actual content: -H,-n, and -b.

The -u or --unix-byte-offsets option is used to report Unix-style byte offsets. This switch causes grep to report byte offsets as if the file were a Unix-style text file, with CR characters stripped off. This will produce results identical to running grep on a Unix machine.

Finally, the grep command has options for controlling the context lines that are displayed around matching lines. The -A or --after-context option prints a specified number of lines of trailing context after matching lines. The -B or --before-context option prints a specified number of lines of leading context before matching lines. The -C or --context option prints a specified number of lines of output context.

All of these options place a line containing a group separator (--) between contiguous groups of matches.

grep options explained for beginners:

The 'grep' command is a utility tool in Unix and Linux systems that allows you to search for patterns within files or streams of data. It is a powerful tool that can be used to quickly find specific pieces of text in a large amount of data.

Here are the different options available for the 'grep' command, along with a brief explanation of what they do:

-m NUM, --max-count=NUM

This option tells 'grep' to stop searching a file after it has found a certain number of matching lines. The number of matching lines to search for is specified by the NUM parameter.

-o, --only-matching

This option tells 'grep' to only output the parts of the matching lines that actually matched the search pattern. The matched parts are printed on separate output lines.

-q, --quiet, --silent

This option tells 'grep' to be quiet and not write anything to standard output. If a match is found, 'grep' will exit immediately with a zero status, even if an error was detected.

-s, --no-messages

This option suppresses error messages that may occur if files being searched are not found or unreadable.

-b, --byte-offset

This option tells 'grep' to print the byte offset of each matched line within the input file before printing the line itself. If the '-o' option is used as well, 'grep' will print the offset of the matched pattern itself.

-H, --with-filename

This option tells 'grep' to print the filename for each match. This is the default behavior when searching for patterns in multiple files.

-h, --no-filename

This option tells 'grep' to suppress the filename from being printed for each match. This is the default behavior when searching for patterns in a single file or standard input.

--label=LABEL

This option allows you to specify a label for input that is actually coming from standard input. This can be useful when implementing tools like 'zgrep'.

-n, --line-number

This option tells 'grep' to print the line number of each matched line within the input file before printing the line itself.

-T, --initial-tab

This option makes sure that the first character of each matched line's content is aligned with a tab stop, so that the alignment of tabs looks normal. This is useful when using options like '-H', '-n', and '-b'. It also causes the line number and byte offset (if present) to be printed in a minimum size field width.

-u, --unix-byte-offsets

This option tells 'grep' to report Unix-style byte offsets. It has no effect on platforms other than MS-DOS and MS-Windows.

-Z, --null

This option outputs a zero byte (the ASCII NUL character) instead of the character that normally follows a file name. This is useful for processing arbitrary file names, even those that contain newline characters.

-A NUM, --after-context=NUM

This option tells 'grep' to print a certain number of lines of trailing context after each matched line. The number of lines to print is specified by the NUM parameter. A line containing a group separator (--) is placed between contiguous groups of matches.

-B NUM, --before-context=NUM

This option tells 'grep' to print a certain number of lines of leading context before each matched line. The number of lines to print is specified by the NUM parameter. A line containing a group separator (--) is placed between contiguous groups of matches.

-C NUM, -NUM, --context=NUM

This option tells 'grep' to print a certain number of lines of both leading and trailing context around each matched line.

You can use different options to modify the behavior of grep. For example, you can use the "-i" option to ignore case, or the "-r" option to search recursively through directories.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [GNU grep manual](https://www.gnu.org/software/grep/manual/)
- [GNU sed manual](https://www.gnu.org/software/sed/manual/)
- [GNU Awk User's Guide](https://www.gnu.org/software/gawk/manual/)
