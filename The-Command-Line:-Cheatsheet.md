## Learn more about Linux Commandline

> To read more about Linux Commandline read here: [Linux Command Line](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/04_Linux_CommandLine.md)

___

## Index

- Basic Utilities
  - Working with file system/directories
  - Working with files
  - Searching/Looking for information
  - Package Management
  - General maintenance
- System and Services
- Processes

___

## Basic Utilities:

### Working with file system/directories

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |Accessing Directories|`pwd`   |Print working directory| `pwd`||
|2.  |Accessing Directories|`cd ~` or `cd`   |change to home directory| `cd ~`||
|3.  |Accessing Directories|`cd -`   |Change to previous directory (- (minus))| `cd -`||
|4.  |Accessing Directories|`echo $HOME`   |$HOME holds the home directory path| `echo $HOME`||
|5.  |Exploring File System|`ls -[flags]`|show files and folders in current directory, have many flags| `ls-a`|`-a` flagwill also show the hidden ones|
|6.  |Exploring File System|`tree -[flags]`|shows the tree structure of the file system| `tree -d`|`-d` view just the directories suppress listing file names|
|7.  |Manipulating Directories|`mkdir -[flags] [directory-name]/[path]`|Creates directory at current path or path provided| `mkdir abc`; `mkdir abc/def`; `mkdir -p abc/def`|First example will create directory 'abc', Second will created directory 'def' inside directory 'abc' if 'abc' exists otherwise give error. Using `-p` option will create 'abc' and then 'def' inside that even abc doesn't exist at start.|
|8.  |Manipulating Directories|`rmdir [directory-name]`|Removes directory| `rmdir abc`; `rm -rf abc`|First example will remove directory if it is empty. `rm -rf` will recursively remove directory its sub directories and files.|

### Working with files

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1. |Working with files|`cat [file]`  |Used to type output a file (or combine files)|`man abc.conf`| For long files you cannot scroll|
|2. |Working with files|`tac [file]`  |Used to look at a file backwards, starting with the last line.)|`man abc.conf`| For long files you cannot scroll|
|3. |Working with files|`less [file]`  |Used to type output a file, used for long files |`less abc.conf`| With pagination, also possible to search. For options [Read Here](https://github.com/Ravi-Upadhyay/linux-playground/wiki/The-Command-Line:-Working-with-Files)|
|4. |Working with files|`head [file]`  |Used to show first few lines of the file|`head abc.conf`|By default outputs 10 lines to change that behavior use 'head -15 abc.conf'|
|5. |Working with files|`tail [file]`  |Used to show last few lines of the file|`tail abc.conf`|By default outputs 10 lines to change that behavior use 'head -15 abc.conf'|
|6. |Working with files|`mv [file_name] [new_file_name]`  |Used to move as well as rename file name|`mv file1 new_file1`; `mv file1 abc/file1`| When using same location, it will rename existing file|
|7. |Working with files|`rm -[flags] [file_name]`  |Remove file|`rm file1` ; `rm -f file1` ; `rm -i file1`| `-f` flag stands for forcefully and `-i` stands for interactive|

### Searching/Looking for information

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1. |Locating Applications|`which [app_name]`  |Utility to locate programs|`which diff`|To know more [Read here](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/04_Linux_CommandLine.md)|
|2. |Locating Applications|`whereis [app_name]`  |Looks for packages in broader range of system directories|`whereis diff`||
|3. |Locating Files       |`locate [file_name]`  |Looks for the file named || [More Info](https://github.com/Ravi-Upadhyay/linux-playground/wiki/The-Command-Line:-Working-with-Files)|
|4. |Finding Files        |`find [root_path][-name][-type][file_name]` | Finds the file in directory and subdirectories down to the path||[More Info](https://github.com/Ravi-Upadhyay/linux-playground/wiki/The-Command-Line:-Working-with-Files)
|5. |Manual - man      |`man <command/package>` | Searches and displays the information about socket  | `man socket` | Note that there might be many chapters about socket, it displays one |
|6. |Manual - man      |`man -f <command/package>` | Display a list of all the chapters about socket, if multiple chapters exists  | `man -f socket` |  |
|7. |Manual - man      |`man -a <command/package>` | Opens all chapters, displays all the chapters which you can read continously | `man -a socket` |  |
|8. |Manual - man      |`man -k <command/package>` and `apropos socket` | Searches and displays the list of all packages which contain the word 'socket' | `man -k socket` and `apropos socket` |  |

### Package Management

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |package management - debian |`dpkg --list`|List all the packages which are installed|`dpkg --list \| less`|Tip: It will be good idea to use in combination with `less` |
|2.  |package management - debian |`dpkg --listfiles [package-name]`|List all the files related to mentioned package|`dpkg --listfiles bzip2 \| less`|`bzip2` is an example of a package|
|3.  |package management - debian |`dpkg --remove [package-name]`|Remove the mentioned package|`dpkg --remove bzip2`|`bzip2` is an example of a package|
|4.  |package management - debian |`sudo apt-cache search [package-name]`|Search for the mentioned package in repositories|`sudo apt-cache search wget2`|`wget` is an example of a package, used to download websites|
|5.  |package management - debian |`sudo apt-get install [package-name]`|Install the mentioned package|`sudo apt-get install wget2`|Will also install the dependencies, if any|
|6.  |package management - debian |`sudo apt-get remove [package-name]`|Remove the mentioned package|`sudo apt-get remove wget2`|Will also remove the dependencies, if any|

### General maintenance

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |              |`history`|shows the history of commands issued.|`history`||
|2.  |              |`man <command>`  |Very extensive documentation of linux commands (Manual)|`man systemctl`|| 
|3.  |shutdown      |`shutdown -h` |halt or power off the system| `sudo shutdown -h 10:00 "Shut down for the scheduled maintenance"`|When using multi-user system, notify all the users prior to shutdown|
|4.  |shutdown      |`shutdown -r` |reboot the system| `sudo shutdown -r`|Should always use shutdown command for reboot [Read More](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/04_Linux_CommandLine.md)|
|5.  |shutdown      |`shutdown -c` |cancel the pending shutdown when used with time| `sudo shutdown -c`||
___

## System and Services:

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |systemd/systemctl|<code>sudo systemctl start&#124;stop&#124;restart \<service\></code>|Starting, stopping, restarting a service (using nfs as an example) on a currently running system|`sudo systemctl start nfs.service`|In most cases `.service` can be omitted.|
|2.  |systemd/systemctl|<code>sudo systemctl enable&#124;disable \<service\></code>| Enabling or disabling a system service from starting up at system boot | `sudo systemctl enable nfs.service`|In most cases `.service` can be omitted.|

___

## Processes:

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |List Processes |<code>ps</code>|List down all the processes running on the system|`ps`|In most cases `.service` can be omitted.|
|2.  |Kill Process|<code>sudo systemctl enable&#124;disable \<service\></code>| Enabling or disabling a system service from starting up at system boot | `sudo systemctl enable nfs.service`|In most cases `.service` can be omitted.|
|3.  |Kill Process|<code>sudo systemctl enable&#124;disable \<service\></code>| Enabling or disabling a system service from starting up at system boot | `sudo systemctl enable nfs.service`|In most cases `.service` can be omitted.|