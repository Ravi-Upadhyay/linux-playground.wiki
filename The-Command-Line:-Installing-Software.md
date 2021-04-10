## Index
  - Package Managers

___

## Package managers: 

![package manager in linux](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/Assets/Package_Managers_Liinux.png)

### Low-level tools

- **Low-level tool** (such as **dpkg** or **rpm**) takes care of the details of unpacking individual packages,

### High-level tools

- Most of the time users need to work only with the high-level tool, which will take care of calling the low-level tool as needed.
- Dependency resolution is a particularly important feature of the high-level tool, as it handles the details of finding and installing each dependency for you.

#### APT - Advanced Packaging Tool

- Underlying package management system that manages software on Debian-based systems.

#### YUM

- Yum is an open source command-line package-management utility for the RPM-compatible Linux systems that belongs to the Red Hat family.
- Fedora and RHEL 8 have replaced yum with dnf, which has less historical baggage, has nice new capabilities and is mostly backwards-compatible with yum for day-to-day commands.

#### Zypper

- Zypper is the package management system for the SUSE/openSUSE family and is also based on RPM. 
- Zypper also allows you to manage repositories from the command line. 

___