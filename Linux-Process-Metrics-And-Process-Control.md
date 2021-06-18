## Index

- [Load Average](#load-average)

___

## Load Average<a name="load-average"></a>

>The load average is the average of the load number for a given period of time. It takes into account processes that are:

- Actively Running on CPU
- Considered runnable, but waiting for a CPU to become available
- Sleeping: i.e. waiting for some kind of resource (typically, I/O) to become available.

**Note:** Linux differs from other UNIX-like operating systems in that it includes the sleeping processes. Furthermore, it only includes so-called uninterruptible sleepers, those which cannot be awakened easily.

The load average can be viewed by running `w`, `top` or `uptime`. We will explain the numbers on the next page.

___

