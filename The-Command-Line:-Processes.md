## Index

- [PS Command](#ps-command)
- [PS TREE Command](#pstree-command)
- [TOP Command](#top-command)
- [Scheduling Future Processes](#scheduling-future-processes)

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