## Learn more about Linux Commandline

> To read more about Linux Commandline read here: [Linux Command Line](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/04_Linux_CommandLine.md)

___

## Index

- Basic Utilities
- System and Services

___

## Basic Utilities:

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |              |`pwd`   |Print working directory| `pwd`||
|2.  |              |`ls -[flags]`|show files and folders in current directory, have many flags| `ls-a`|`-a` flagwill also show the hidden ones|
|3.  |              |`history`|shows the history of commands issued.|`history`||
|4.  |              |`man <command>`  |Very extensive documentation of linux commands (Manual)|`man systemctl`|| 
|5.  |Working with files|`cat [file]`  |Used to type output a file (or combine files)|`man abc.conf`||
|6.  |Working with files|`head [file]`  |Used to show first few lines of the file|`head abc.conf`||
|7.  |Working with files|`tail [file]`  |Used to show last few lines of the file|`tail abc.conf`||
___

## System and Services:

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |systemd/systemctl|<code>sudo systemctl start&#124;stop&#124;restart \<service\></code>|Starting, stopping, restarting a service (using nfs as an example) on a currently running system|`sudo systemctl start nfs.service`|In most cases `.service` can be omitted.|
|2.  |systemd/systemctl|<code>sudo systemctl enable&#124;disable \<service\></code>| Enabling or disabling a system service from starting up at system boot | `sudo systemctl enable nfs.service`|In most cases `.service` can be omitted.|