## Index

- [Load Average](#load-average)
  - Interpreting Load Average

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

