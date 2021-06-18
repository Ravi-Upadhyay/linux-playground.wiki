The purpose of this wiki is to create a place to have all learnings about Linux. Because Linux is an integral part of the software development skillset. But in my case, I have worked on Linux system on and off as per organization needs. So it will be better and efficient for me to have such a system.

___

## Index

- What is Linux
- Families of Distributions
- Important Terminologies
- Booting Process
- File System
- Processes
- The Command Line
- Trusted Documentation
- External Links

___

## What is Linux

> Linux borrows heavily from the well-established UNIX operating system. It was written to be a free and open source system to be used in place of UNIX, which at the time was designed for computers much more powerful than PCs and was quite expensive.

- __Unix__ was originally developed in __1969__ by a group of AT&T employees _Ken Thompson, Dennis Ritchie, Douglas McIlroy, and Joe Ossanna_ at Bell Labs.
- There are various Unix variants available in the market. Solaris Unix, AIX, HP Unix and BSD are a few examples.
- **Linux** is also a version of Unix, that is freely available. 
- Linux accesses many features and services through files and file-like objects.
- Linux is a fully multi-tasking, multi-user operating system, with built-in networking and service processes known as daemons.
- Linux is developed by a loose confederation of developers from all over the world, collaborating over the Internet, with Linus Torvalds at the head. Technical skill and a desire to contribute are the only qualifications for participating.

___

## Families of Distributions

1. Red hat family system (including CentOS and Fedora)
2. SUSE family system (including openSUSE)
3. Debian family system (including Ubuntu and Linux mint)

For the complete details about the different distributions: [Linux Distributions in Detail](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/01_Linux_Distributions.md)

![Linux_Distribution](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/Assets/Linux_Distribution.png)

___

## Important Terminologies

1. __Kernel:__ The kernel is considered the brain of the Linux operating system. It controls the hardware and makes the hardware interact with the applications.
2. __Distribution:__ A distribution also known as Distros is a collection of programs combined with the Linux kernel to make up a Linux-based operating system.
3. __Boot loader:__ The boot loader, as the name implies, is a program that boots the operating system. Two examples of a boot loader are `GRUB` and `ISOLINUX`.
4. __Service:__ A service is a program that runs as a background process. Some examples of the service are `httpd`, `nfsd`, `ntpd`, `ftpd` and `named`.
5. __File system:__ A filesystem is a method for storing and organizing files in Linux. Some examples of filesystems are `ext3`, `ext4`, `FAT`, `XFS` and `Btrfs`.
6. __X window system:__ The X Window System provides the standard toolkit and protocol to build graphical user interfaces on nearly all Linux systems.
7. __Desktop environment:__ The desktop environment is a graphical user interface on top of the operating system. GNOME, KDE, Xfce and Fluxbox are some examples of the desktop environment.
8. __Command line:__ The command line is an interface for typing commands on top of the operating system.
8. __Shell:__ The Shell is the command line interpreter that interprets the command line input and instructs the operating system to perform any necessary tasks and commands. For example, `bash`, `tcsh` and `zsh`.

___

## Booting Process

![Linux_Boot_Process](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/Assets/Linux_Boot_Process.jpg)

For the detailed understanding read this: [Linux Boot Process](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/02_Linux_Boot_Process.md)

- After booting process, Kernel initiates the `init` process `/sbin/init`. This then become initial process and that starts another process to get the system running. 
- `systemd` Systems with `systemd` start up faster than those with earlier `init` methods. This is largely because it replaces a serialized set of steps with aggressive parallelization techniques, which permits multiple services to be initiated simultaneously.
- `/sbin/init` now just points `/lib/sysetmd/systemd`.

___

## File System

Different types of filesystems supported by Linux:

- Conventional disk filesystems: ext2, ext3, ext4, XFS, Btrfs, JFS, NTFS, etc.
- Flash storage filesystems: ubifs, JFFS2, YAFFS, etc.
- Database filesystems
- Special purpose filesystems: procfs, sysfs, tmpfs, squashfs, debugfs, etc.

For the detailed understanding read this: [Linux Filesystem](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/03_Linux_Filesystem.md)

___

## Processes

A process is simply an instance of one or more related tasks (threads) executing on your computer. It is not the same as a program or a command. A single command may actually start several processes simultaneously. Some processes are independent of each other and others are related. A failure of one process may or may not affect the others running on the system

For the detailed understanding read this: [Linux Processes](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/04_Linux_Processes.md)

___

## The Command Line

For a detailed understanding of the command line read this: [Linux Command Line](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/04_Linux_CommandLine.md)

For the commonly used commands see [My cheatsheet](https://github.com/Ravi-Upadhyay/linux-playground/wiki/My-Cheat-sheet)

___

## Trusted Documentation

1. [Linux Man Pages Online](https://man7.org/linux/man-pages/)
2. [Gentoo Handbook](https://www.gentoo.org/support/documentation/)
3. [Ubuntu Documentation](https://help.ubuntu.com/community/CommunityHelpWiki)

___

## External Links

1. [List of Linux Distributions](https://lwn.net/Distributions/)


