# 3 Processes and signals: what is running right now

Everything on a Linux machine is a **process**. The program is a file sitting on disk, and when you run it, it becomes a process with a number, an owner, a state and a parent. The difference between a program and a process is the difference between a recipe and a meal: one recipe, twenty meals.  

Every process has a **PID**, a unique number, and a **PPID**, the number of the process that started it. The first process in the system has PID 1 and it starts everything after it, and the whole process tree comes from there.  

## States

A process moves through states, and the ones that matter:  

- `R`: running now or ready to run
- `S`: sleeping, waiting for something, which is normal for most processes most of the time
- `D`: sleeping in a way that cannot be interrupted, waiting on the disk or the network
- `Z`: a zombie, finished but its parent has not read the result yet
- `T`: stopped, usually by `Ctrl+Z`

`D` is the one that makes people say the machine hung. The process is not stuck, it is waiting for the disk and the disk is not answering. And a zombie is not a problem by itself, but hundreds of them means a program is not calling `wait` on its children.  

## Signals

To stop a process you do not kill it, you send it a **signal**. The best known:  

- `SIGTERM`, number 15: the polite request to shut yourself down. The program can catch this one and clean up before exiting
- `SIGKILL`, number 9: not a request, the kernel kills it. The program cannot catch it and cannot clean up
- `SIGINT`, number 2: what gets sent when you press `Ctrl+C`
- `SIGHUP`, number 1: originally meant the line dropped, now often used to mean re-read your config

The rule I learned the hard way: send `SIGTERM` first, wait, then `SIGKILL`. Whoever jumps straight to `kill -9` leaves locked files and half-written data behind. `kill -9` is not faster, it just stops the program from cleaning up.  

## The lab

### Step 1: watch a process you started yourself

```
cd /tmp/lab
cat > demo.sh <<'IN'
#!/bin/bash
sleep 300 &
CHILD=$!
echo "child pid: $CHILD"
ps -o pid,ppid,stat,cmd -p "$CHILD" -p $$
IN
bash demo.sh
```

The file does three things: it runs `sleep 300` in the background, the `&` is what puts it in the background, it saves the number in the variable `CHILD`, then prints that number and shows two lines from `ps`.  

`ps` is the process listing tool. `-o` picks the columns you want: `pid` the number, `ppid` the parent's number, `stat` the state, `cmd` the command. `-p` selects processes by number.  

Real output:  

```
child pid: 951
   PID   PPID STAT CMD
   950    946 S    bash demo.sh
   951    950 S    sleep 300
```

Read the table. Process 950 is the shell running the script and its parent is 946. Process 951 is `sleep` and its parent is 950. State `S` for both means sleeping and waiting.  

What this proves: the relation between processes is a tree, every process has a parent, and the parent number is what links it to the line above it.  

What will differ on your machine: the numbers. PIDs climb with every new process and wrap around when they hit the maximum.  

### Step 2: send a signal and see what happens to the process

```
sleep 300 &
P=$!
kill $P
wait $P
echo "wait status: $?"
```

The first command starts a process in the background, the second saves its number in the variable `P`, the third sends the default signal `SIGTERM`, the fourth waits for its result, and the fifth prints the exit code.  

Real output:  

```
wait status: 143
```

143 is not random: 128 plus 15, and the signal number is 15, so the process was terminated by `SIGTERM`. Send `SIGKILL` instead and you get 137, which is 128 plus 9.  

What this proves: `kill` does not kill, it sends a signal. The name is misleading, and that is exactly why people think they must use `-9` to actually kill something.  

What will differ on your machine: nothing. 143 is the same on any system because these numbers are agreed.  

### Step 3: list the signal names

```
kill -l | head -3
```

`-l` means list, show the signal names and numbers. Real output, the first three lines:  

```
 1) SIGHUP	 2) SIGINT	 3) SIGQUIT	 4) SIGILL	 5) SIGTRAP
 6) SIGABRT	 7) SIGBUS	 8) SIGFPE	 9) SIGKILL	10) SIGUSR1
11) SIGSEGV	12) SIGUSR2	13) SIGPIPE	14) SIGALRM	15) SIGTERM
```

What this proves: there are about 64 signals and each has a fixed meaning. When you see a program die with number 11, you now know it was `SIGSEGV`, meaning it read memory that was not its own.  

### Step 4: look at a process priority

```
nice -n 10 sleep 30 &
N=$!
ps -o pid,ni,cmd -p $N
kill $N
```

`nice` runs the command with a different priority. The value runs from -20, the highest priority, to 19, the lowest, and the default is zero. `ni` in `ps` is the priority column.  

Real output:  

```
   PID  NI CMD
   956  10 sleep 30
```

What this proves: priority is set per process and `nice` is the tool. Notice an ordinary user can only lower the priority, raising the number, and cannot raise it above zero, which is deliberate so nobody takes the whole machine.  

What will differ on your machine: the PID.  

### Step 5: look at the machine as a whole

```
top -bn1 | head -6
```

`top` shows live processes. `-b` means batch, print and exit instead of the interactive screen, and `-n1` means one round.  

Real output:  

```
top - 06:01:04 up 4 min,  0 users,  load average: 0.00, 0.00, 0.00
Tasks:  66 total,   1 running,  64 sleeping,   0 stopped,   1 zombie
%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni,100.0 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   1993.4 total,   1546.3 free,     73.7 used,    373.4 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.   1685.4 avail Mem
```

The first line has `load average`, three numbers for the average load over the last minute, five minutes and fifteen minutes. The second counts processes by state and shows one zombie. The third breaks down CPU time, and `id` is idle, here 100%, meaning the CPU is completely free. The last two lines are memory.  

What this proves: the machine's health is read from these numbers before anything else. High load with `id` near zero means the machine is genuinely busy. High load with high `wa` means the problem is the disk, not the CPU.  

What will differ on your machine: every number. The shape stays the same, and if your `load average` sits above the number of CPU cores for a sustained period something is eating the machine.  

### Step 6: find the memory that is actually available

```
free -h
```

`-h` means human, readable units.  

```
               total        used        free      shared  buff/cache   available
Mem:           1.9Gi        74Mi       1.5Gi       0.0Ki       362Mi       1.6Gi
Swap:             0B         0B          0B
```

Look at the last two columns. `buff/cache` is memory used to cache files and it is not lost, the system lets it go the moment it needs it. `available` is the number that matters to you, not `free`.  

What this proves: `free` on its own scares people because it says free memory is low while the system is fine. `available` is the right answer to how much is left.  

What will differ on your machine: the numbers, and whether swap exists at all.  

## Something that makes a difference

When someone tells you the machine went down, the first two commands you type are `free -h` and `top -bn1 | head -6`. The first tells you whether memory ran out and the second tells you what is eating the CPU. Both take a second and save you fifteen minutes of guessing.  
