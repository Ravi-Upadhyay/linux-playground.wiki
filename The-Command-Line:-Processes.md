## Index

- [PS Command](#ps-command)
- [PS TREE Command](#pstree-command)
- [TOP Command](#top-command)
- [Scheduling Future Processes](#scheduling-future-processes)
  - At Utility
  - Cron Utility
- [Sleep](#sleep)

## The PS Command<a name="ps-command"></a>

`ps` provides information about currently running processes keyed by PID. If you want a repetitive update of this status, you can use `top` or other common variants `atop` or `htop`.

### Popular options of PS Command

|#   |Command Family|Command |Description|Examples|Comments|
|:---|:-------------|:-------|:----------|:-------|:-------|
|1.  |List Processes|`ps`       |Display all processes running under the current shell| `ps`||
|2.  |List Processes|`ps -u [username]`   |Display information of processes for a specified username| `ps -u root`||
|3.  |List Processes|`ps -ef`   |Displays all the processes in the system in full detail| `ps -ef`||
|4.  |List Processes|`ps -eLf`  |Displays one line of information for every thread (remember, a process can contain multiple threads).| `ps -eLf`||
|5.  |List Processes|`ps aux`   |Displays all the processes from all the users, along attributes.| `ps aux`||
|6.  |List Processes|`ps axo [column-names]`   |Displays process in specified structure.| `ps axo stat, priority, pid, pcpu, comm`||

___

## PSTREE Command<a name="pstree-command"></a>

`pstree` displays the processes running on the system in the form of a tree diagram showing the relationship between a process and its parent process and any other processes that it created. Repeated entries of a process are not displayed, and threads are displayed in curly braces.

___

## TOP Command<a name="top-command"></a>

Use top to get constant real-time updates (every two seconds by default), until you exit by typing q. top clearly highlights which processes are consuming the most CPU cycles and memory (using appropriate commands from within top).

![TOP Command Process Monitoring](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/Assets/TOP_Process_Monitor.png)

### First Line of the output

- How long the system has been up
- How many users are logged on
- What is the load average

### Second Line of the output

- Total number of processes 
- The number of running 
- Sleeping 
- Stopped
- Zombie processes

### Third Line of the output

- How the CPU time is being divided between the users (us) and the kernel (sy) by displaying the percentage of CPU time used for each.
- The percentage of user jobs running at a lower priority (niceness - ni) is then listed. Idle mode (id) should be low if the load average is high, and vice versa. The percentage of jobs waiting (wa) for I/O is listed. Interrupts include the percentage of hardware (hi) vs. software interrupts (si). Steal time (st) is generally used with virtual machines, which has some of its idle CPU time taken for other uses.

### The Fourth and Fifth Lines of the output

The fourth and fifth lines of the top output indicate memory usage, which is divided in two categories:

- Physical memory (RAM) – displayed on line 4.
- Swap space – displayed on line 5.

### Process List Output 

- Process Identification Number (PID)
- Process owner (USER)
- Priority (PR) and nice values (NI)
- Virtual (VIRT), physical (RES), and shared memory (SHR)
- Status (S)
- Percentage of CPU (%CPU) and memory (%MEM) used
- Execution time (TIME+)
- Command (COMMAND).

### Interactive Keys with Top

|Command |Output                                              |
|:-------|:---------------------------------------------------|
|t	 |Display or hide summary information (rows 2 and 3)  |
|m	 |Display or hide memory information (rows 4 and 5)   |
|A	 |Sort the process list by top resource consumers|
|r	 |Renice (change the priority of) a specific processes|
|k	 |Kill a specific process|
|f	 |Enter the top configuration screen|
|o	 |Interactively select a new sort order in the process list|

___

## Scheduling Future Processes<a name="scheduling-future-processes"></a>

### At Utility

You can use the at utility program to execute any non-interactive command at a specified time, as illustrated in the diagram:

![Scheduling_Process_In_Future_Using_at](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/Assets/Process_Scheduling_Future_At.jpg)

### Cron Utility

- **cron** is a time-based scheduling utility program. It can launch routine background jobs at specific times and/or days on an on-going basis.
- **cron** is driven by a configuration file called `/etc/crontab` (cron table), which contains the various shell commands that need to be run at the properly scheduled times.
- There are both system-wide **crontab** files and individual user-based ones.
- Each line of a **crontab** file represents a job, and is composed of a so-called **CRON expression**, followed by a shell command to execute.

#### Each line of the crontab file will contain 6 fields:

|Field	|Description	|Values                           |
|:------|:--------------|:--------------------------------|
|MIN	|Minutes	|0 to 59                          |
|HOUR	|Hour field	|0 to 23                          |
|DOM	|Day of Month	|1-31                             |
|MON	|Month field	|1-12                             |
|DOW	|Day Of Week	|0-6 (0 = Sunday)                 |
|CMD	|Command	|Any command to be executed       |

````bash
# open crontab editor to edit existing jobs or create new
crontab -e

# can go to /etc/crontab
vi /etc/crontab
````
___

## Sleep 

- The application can be made to sleep (wait) until it can complete its work. Such a delay might be to mount the backup device and prepare it for writing.
- **sleep** suspends execution for at least the specified period of time, which can be given as the number of seconds (the default), minutes, hours, or days.

````bash
# sleep NUMBER[SUFFIX]...
sleep 10s
````

- SUFFIX may be:
  - s for seconds (the default)
  - m for minutes
  - h for hours
  - d for days.
- Sleep and at are quite different; sleep delays execution for a specific period, while at starts execution at a later time.
___



