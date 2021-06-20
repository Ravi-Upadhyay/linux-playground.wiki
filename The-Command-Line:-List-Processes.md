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


___