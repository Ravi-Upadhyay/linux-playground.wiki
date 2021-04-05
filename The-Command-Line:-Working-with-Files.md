## Index

- Viewing files
- Standard file streams
- I/O redirection
- Searching the files
  - Locate 
  - Wild cards for search
  - Find

___

## Viewing files

### less

Used to view larger files because it is a paging program. It pauses at each screen full of text, provides scroll-back capabilities, and lets you search and navigate within the file. **Note:** Use `/` to search for a pattern in the forward direction and `?` for a pattern in the backward direction. An older program named more is still used, but has fewer capabilities: "less is more".

### 

___

## Standard file streams

When commands are executed, by default there are three standard file streams (or descriptors) always open for use: standard input (standard in or stdin), standard output (standard out or stdout) and standard error (or stderr).

|Symbolic Name|Name            |Value     |Example                         |
|:---------|:------------------|:---------|:-------------------------------|
|stdin     |standard input     |0         |keyboard                        |
|stdout    |standard output    |1         |terminal                        |
|stderr    |standard error     |2         |log file                        |

___

## I/O Redirection

Through the command shell, we can redirect the three standard file streams so that we can get input from either a file or another command, instead of from our keyboard, and we can write output and errors to files or use them to provide input for subsequent commands.

For example, if we have a program called **do_something** that reads from `stdin` and writes to `stdout` and `stderr`, we can change its input source by using the less-than sign ( `<` ) followed by the name of the file to be consumed for input data:

```bash
$ do_something < input-file
```

If you want to send the output to a file, use the greater-than sign (>) as in:

```bash
$ do_something > output-file
```

Because `stderr` is not the same as `stdout`, error messages will still be seen on the terminal windows in the above example.

If you want to redirect `stderr` to a separate file, you use stderr’s file descriptor number (2), the greater-than sign (>), followed by the name of the file you want to hold everything the running command writes to `stderr`:

```bash
$ do_something 2> error-file
```
Note: By the same logic, do_something 1> output-file is the same as do_something > output-file.

A special shorthand notation can send anything written to file descriptor 2 (stderr) to the same place as file descriptor 1 (stdout): 2>&1.

```bash
$ do_something > all-output-file 2>&1
```

bash permits an easier syntax for the above:

```bash
$ do_something >& all-output-file
```

___

## Searching the files

### Locate

- The `locate` utility program performs a search taking advantage of a previously constructed database of files and directories on your system.
- `locate` utilizes a database created by a related utility, `updatedb`. Most Linux systems run this automatically once a day. However, one can run manually also. 

```bash
$ locate zip | grep bin
```

### Wild cards for search

|Wild Card   |Description                                   |Example                                                                   |
|:-----------|:---------------------------------------------|:-------------------------------------------------------------------------|
|?           |Matches any single character                  |If you know the first two letters of a three-letter .out file `ls ba?.out`|
|*           |Matches any string of characters              |If you want to search all files having .out extension `ls *.out`          |
|[set]       |Matches any character in the set of characters|For example [adf] will match any occurrence of a, d, or f                 |
|[!set]      |Matches any character not in the set of characters||

### Find

- `find` is an extremely useful and often-used utility program in the daily life of a Linux system administrator. 
- Commonly used options to shorten the list include `-name` (only list files with a certain pattern in their name).
- `-iname` (also ignore the case of file names).
- `-type` (which will restrict the results to files of a certain specified type, such as d for directory, l for symbolic link, or f for a regular file.
- Another good use of find is being able to run commands on the files that match your search criteria. The `-exec` option is used for this purpose.
- One can also use the -ok option, which behaves the same as -exec, except that find will prompt you for permission before executing the command.
- Here, `-ctime` is when the inode metadata (i.e. file ownership, permissions, etc.) last changed; it is often, but not necessarily, when the file was first created. 
- You can also search for accessed/last read `-atime` or modified/last written `-mtime` times. 
- The number is the number of days and can be expressed as either a number (n) that means exactly that value, +n, which means greater than that number, or -n, which means less than that number. There are similar options for times in minutes (as in -cmin, -amin, and -mmin).

```bash
#Searching for files and directories named gcc
$ find /usr -name gcc

#Searching only for directories named gcc
$ find /usr -type d -name gcc

#To find and remove all files that end with .swp: 
$ find -name "*.swp" -exec rm {} ’;’

```
___