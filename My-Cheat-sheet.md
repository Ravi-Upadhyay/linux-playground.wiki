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
___

## System and Services:

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |systemd/systemctl|<code>sudo systemctl start&#124;stop&#124;restart \<service\></code>|Starting, stopping, restarting a service (using nfs as an example) on a currently running system|`sudo systemctl start nfs.service`|In most cases `.service` can be omitted.|
|2.  |systemd/systemctl|<code>sudo systemctl enable&#124;disable \<service\></code>| Enabling or disabling a system service from starting up at system boot | `sudo systemctl enable nfs.service`|In most cases `.service` can be omitted.|