# Windows Subsystem for Linux

WSL allows us to run Linux-based distros from Windows. 

- With WSL2, Linux Kernel runs on Hyper VM with windows NT Kernel. 
- Added support for Windows Applications, VS Code, Edge Browser, Docker etc
- GUI support is also added, which means GUI applications of Linux should work.
- Audio and Video support is added. 

The purpose of this document is to compile and maintain information related to this.

___

## Index

 - Useful Commands WSL (From Windows)
 - Useful Commands Linux (From WSL) 
 - Setting up WSL for Developer
 - Useful Resources Over Web

___

## Useful Commands WSL

|#   |Command                                     |Description                                                           |
|:---|:-------------------------------------------|:---------------------------------------------------------------------|                      
|1.  |`wsl -l -v`                                 |List installed Linux distros with WSL version they using              |
|2.  |`wsl --set-version <distro> <version>`      |Change which WSL version distro uses, i.e.`wsl --set-version ubuntu 2`|
|3.  |`wsl --set-default-version <version>`       |Default WSL version distro uses. Will be applicable to new distros    |

___

## Useful Commands Linux (From WSL)

|#   |Command                                     |Description                                                           |
|:---|:-------------------------------------------|:---------------------------------------------------------------------|                      
|1.  |`code .`                                    |Launches an addon of VS code. Which initiates VS Code on Linux and UI on Windows.|

___

## Setting up WSL for Developer

For Complete documentation - [Microsoft Documentation](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)

- Recommended using the new Windows Terminal. [Microsoft Documentation - Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal/)
- 

___

## Useful Resources Over Web

- [Video - What's new in WSL2](https://www.youtube.com/watch?v=MrZolfGm8Zk)
- [Home Page Microsoft - WSL](https://learn.microsoft.com/en-us/windows/wsl/)
- [Best Practices to Set WSL for Development](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
- [WSL, Guide to use linux and filesystem](https://docs.microsoft.com/en-us/learn/modules/get-started-with-windows-subsystem-for-linux/3-integration-between-linux-and-windows)
