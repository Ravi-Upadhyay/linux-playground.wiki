## Index
  - Package Managers
  - Command Line
    - Low level tools
    - High level tools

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

## Command Line

### Low level tools
#### For Debian Based Systems

```bash
# FOR DEBIAN BASED SYSTEMS
# List all the packages, with less
dpkg --list | less

# List a particular package
dpkg --list | grep python

# See what contain in the particular package
# Here we are using a package name - bzip2
dpkg --listfiles bzip2 | less

# Remove the package
dpkg --remove bzip2
```

#### For RPM Based Systems
```bash
# FOR RPM BASED SYSTEMS
# List a particular package
rpm -qa | grep bzip2

# Get more information about the particular package
rpm -qil bzip2 | less 

# Removing the package
# --test has been used for extra precaution like it will just run the command to see if we can do it but actually will not do anything.
rpm -e --test bzip2

# More information about the source of any package
rpm -q --whatprovides bzip2

# More information about the dependencies
rpm -q --whatrequires bzip2
````

### High level tools
#### For Debian based systems
```bash
# Search for packages, installed and available for install
sudo apt-cache search wget2

# Install a package
sudo apt-get install wget2

# Uninstall/Remove a package
sudo apt-get remove wget2


```

#### For RPM based systems
```bash
# High level tool, list all the packages, the installed one and available to install
sudo yum list "*bzip2*"

# Get info about the packages, even which are not installed
sudo yum ingo lbzip2

# Install packages using yum
sudo yum install bzip2

```