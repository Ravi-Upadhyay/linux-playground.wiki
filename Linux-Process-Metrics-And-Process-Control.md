## Index

- [Load Average](#load-average)
  - Interpreting Load Average
- [Background & Foreground Processes](#bg-and-fg-process)

___

## Load Average<a name="load-average"></a>

>The load average is the average of the load number for a given period of time. It takes into account processes that are:

- Actively Running on CPU
- Considered runnable, but waiting for a CPU to become available
- Sleeping: i.e. waiting for some kind of resource (typically, I/O) to become available.

**Note:** Linux differs from other UNIX-like operating systems in that it includes the sleeping processes. Furthermore, it only includes so-called uninterruptible sleepers, those which cannot be awakened easily.

>The load average can be viewed by running `w`, `top` or `uptime`.

### Interpreting Load Averages

![Load Average](https://github.com/Ravi-Upadhyay/linux-playground/blob/master/LFS101x_Introduction_to_Linux/Assets/Linux_Process_CPU_Utilization.png)

- (Red)    0.45: For the last minute the system has been 45% utilized on average.
- (Orange) 0.17: For the last 5 minutes utilization has been 17%.
- (Yellow) 0.12: For the last 15 minutes utilization has been 12%.
___

## Background & Foreground Processes<a name="bg-and-fg-process"></a>

- Foreground jobs run directly from the shell, and when one foreground job is running, other jobs need to wait for shell access.
- You can run the job in the background and free the shell for other tasks.
- The background job will be executed at lower priority, which, in turn, will allow smooth execution of the interactive tasks.
- You can put a job in the background by suffixing `&` to the command, for example: `updatedb &`.

### Controlling the processes/jobs

- `CTRL + Z` suspend a foreground job.
- `CTRL + C` terminate a foreground job.
- `bg` and `fg` to run the process in the background and foreground, respectively. 

### Managing Jobs - Jobs Utility

- `jobs` utility displays all the jobs running in the background. Shows - Job ID, State and Comaand name.
- `jobs -l` adds the PID of the background jobs.
- **Note:** The background jobs are connected to the terminal window, so, if you log off, the jobs utility will not show the ones started from that window.

```bash
# (1) Initiate the process that occupies the shell (foreground)
sudo apt-get update
# Enter Password for sudo 
# CTRL + Z - suspend the process
bg
# this will send the process to the background to execute

# (2) Initiate the process in the background
sudo apt-get update &

# As this command needs a password, execution will be not complete
# See all jobs in the background
jobs -l

# Move job again to the foreground
fg
# You will be asked to enter the password for sudo

```
___
