# POSIX signals

```bash
[mahdi-laptop ~]# kill -l
 1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL       5) SIGTRAP
 6) SIGABRT      7) SIGBUS       8) SIGFPE       9) SIGKILL     10) SIGUSR1
11) SIGSEGV     12) SIGUSR2     13) SIGPIPE     14) SIGALRM     15) SIGTERM
16) SIGSTKFLT   17) SIGCHLD     18) SIGCONT     19) SIGSTOP     20) SIGTSTP
21) SIGTTIN     22) SIGTTOU     23) SIGURG      24) SIGXCPU     25) SIGXFSZ
26) SIGVTALRM   27) SIGPROF     28) SIGWINCH    29) SIGIO       30) SIGPWR
31) SIGSYS      34) SIGRTMIN    35) SIGRTMIN+1  36) SIGRTMIN+2  37) SIGRTMIN+3
38) SIGRTMIN+4  39) SIGRTMIN+5  40) SIGRTMIN+6  41) SIGRTMIN+7  42) SIGRTMIN+8
43) SIGRTMIN+9  44) SIGRTMIN+10 45) SIGRTMIN+11 46) SIGRTMIN+12 47) SIGRTMIN+13
48) SIGRTMIN+14 49) SIGRTMIN+15 50) SIGRTMAX-14 51) SIGRTMAX-13 52) SIGRTMAX-12
53) SIGRTMAX-11 54) SIGRTMAX-10 55) SIGRTMAX-9  56) SIGRTMAX-8  57) SIGRTMAX-7
58) SIGRTMAX-6  59) SIGRTMAX-5  60) SIGRTMAX-4  61) SIGRTMAX-3  62) SIGRTMAX-2
63) SIGRTMAX-1  64) SIGRTMAX

```


### SIGHUP (1)

The SIGHUP signal is sent to a process when its controlling terminal is closed. It was originally designed to notify the process of a serial line drop (a hangup). In modern systems, this signal usually means that the controlling pseudo or virtual terminal has been closed. Many daemons will reload their configuration files and reopen their logfiles instead of exiting when receiving this signal (Like NGINX). `nohup` is a command to make a command ignore the signal.

### SIGINT (2)

The SIGINT signal is sent to a process by its controlling terminal when a user wishes to interrupt the process. This is typically initiated by pressing Ctrl-C, but on some systems, the "delete" character or "break" key can be used.

### SIGQUIT (3)

The SIGQUIT signal is sent to a process by its controlling terminal when the user requests that the process quit and perform a core dump.

### SIGILL (4)

The SIGILL signal is sent to a process when it attempts to execute an illegal, malformed, unknown, or privileged instruction.

### SIGTRAP (5)

The SIGTRAP signal is sent to a process when an exception (or trap) occurs: a condition that a debugger has requested to be informed of — for example, when a particular function is executed, or when a particular variable changes value.

### SIGABRT (6)

The SIGABRT signal is sent to a process to tell it to abort, i.e. to terminate. The signal is usually initiated by the process itself when it calls abort function of the C Standard Library, but it can be sent to the process from outside like any other signal.

### SIGBUS (7)

The SIGBUS signal is sent to a process when it causes a bus error. The conditions that lead to the signal being sent are, for example, incorrect memory access alignment or non-existent physical address.

### SIGFPE (8)

The SIGFPE signal is sent to a process when it executes an erroneous arithmetic operation, such as division by zero (the name "FPE", standing for `floating-point exception`, is a misnomer as the signal covers integer-arithmetic errors as well).

### SIGKILL (9)

The SIGKILL signal is sent to a process to cause it to terminate immediately (kill). In contrast to `SIGTERM` and `SIGINT`, this signal cannot be caught or ignored, and the receiving process cannot perform any clean-up upon receiving this signal.

### SIGUSR1 (10) and SIGUSR2 (12)

The SIGUSR1 and SIGUSR2 signals are sent to a process to indicate user-defined conditions.

### SIGSEGV (11)

The SIGSEGV signal is sent to a process when it makes an invalid virtual memory reference, or segmentation fault, i.e. when it performs a segmentation violation.

### SIGPIPE (13)

The SIGPIPE signal is sent to a process when it attempts to write to a pipe without a process connected to the other end.

### SIGALRM (14), SIGVTALRM (26) and SIGPROF (27)

The SIGALRM, SIGVTALRM and SIGPROF signal is sent to a process when the time limit specified in a call to a preceding alarm setting function (such as setitimer) elapses. SIGALRM is sent when real or clock time elapses. SIGVTALRM is sent when CPU time used by the process elapses. SIGPROF is sent when CPU time used by the process and by the system on behalf of the process elapses.

### SIGTERM (15)

The SIGTERM signal is sent to a process to request its termination. Unlike the SIGKILL signal, it can be caught and interpreted or ignored by the process. This allows the process to perform nice termination releasing resources and saving state if appropriate. SIGINT is nearly identical to SIGTERM.

### SIGSTKFLT (16)

Stack fault on coprocessor (unused)

### SIGCHLD (17)

The SIGCHLD signal is sent to a process when a child process terminates, is interrupted, or resumes after being interrupted. One common usage of the signal is to instruct the operating system to clean up the resources used by a child process after its termination without an explicit call to the `wait` system call.

### SIGCONT (18)

The SIGCONT signal instructs the operating system to continue (restart) a process previously paused by the `SIGSTOP` or `SIGTSTP` signal. One important use of this signal is in job control in the Unix shell.

### SIGSTOP (19)

The SIGSTOP signal instructs the operating system to stop a process for later resumption.

### SIGTSTP (20)

The SIGTSTP signal is sent to a process by its controlling terminal to request it to stop temporarily. It is commonly initiated by the user pressing Ctrl-Z. Unlike SIGSTOP, the process can register a signal handler for or ignore the signal.

### SIGTTIN (21) and SIGTTOU (22)

The SIGTTIN and SIGTTOU signals are sent to a process when it attempts to read in or write out respectively from the tty while in the background. Typically, these signals are received only by processes under job control; daemons do not have controlling terminals and, therefore, should never receive these signals.

### SIGURG (23)

The SIGURG signal is sent to a process when a socket has urgent or out-of-band data available to read.

### SIGXCPU (24)

The SIGXCPU signal is sent to a process when it has used up the CPU for a duration that exceeds a certain predetermined user-settable value. The arrival of a SIGXCPU signal provides the receiving process a chance to quickly save any intermediate results and to exit gracefully, before it is terminated by the operating system using the SIGKILL signal.

### SIGXFSZ (25)

The SIGXFSZ signal is sent to a process when it grows a file larger than the maximum allowed size.

### SIGWINCH (28)

SIGWINCH means SIGNAL WINDOWS CHANGE and is sent automatically when a terminal detects a change in it's windows size to allow for a redraw.

_"Signal window change"_

The SIGWINCH signal is sent to a process when its controlling terminal changes its size (a window change).

### SIGIO (29)

IDK :)

### SIGPWR (30)

The SIGPWR signal is sent to a process when the system experiences a power failure.

### SIGSYS (31)

The SIGSYS signal is sent to a process when it passes a bad argument to a system call. In practice, this kind of signal is rarely encountered since applications rely on libraries (e.g. libc) to make the call for them.

### SIGRTMIN (34) to SIGRTMAX  (64)

The SIGRTMIN to SIGRTMAX signals are intended to be used for user-defined purposes. They are real-time signals.

- This Signals Are:

`34) SIGRTMIN`   `35) SIGRTMIN+1`  `36) SIGRTMIN+2`  `37) SIGRTMIN+3`
`38) SIGRTMIN+4`  `39) SIGRTMIN+5`  `40) SIGRTMIN+6`  `41) SIGRTMIN+7`  `42) SIGRTMIN+8`
`43) SIGRTMIN+9`  `44) SIGRTMIN+10` `45) SIGRTMIN+11` `46) SIGRTMIN+12` `47) SIGRTMIN+13`
`48) SIGRTMIN+14` `49) SIGRTMIN+15` `50) SIGRTMAX-14` `51) SIGRTMAX-13` `52) SIGRTMAX-12`
`53) SIGRTMAX-11` `54) SIGRTMAX-10` `55) SIGRTMAX-9`  `56) SIGRTMAX-8`  `57) SIGRTMAX-7`
`58) SIGRTMAX-6`  `59) SIGRTMAX-5`  `60) SIGRTMAX-4`  `61) SIGRTMAX-3`  `62) SIGRTMAX-2`
`63) SIGRTMAX-1`  `64) SIGRTMAX`

