# 10 Diagnosis method: from the bottom up

When something stops on a Linux machine people start at the top. They restart the service, change the config, adjust permissions, and an hour later discover the disk was full.  

The right order is the opposite. Start with the things that, if they are wrong, nothing after them works, and each step rules out a whole possibility.  

## The ladder

Step one, space:  

```
df -h /
```

If the percentage is 100 there is no point going further. Every service needs to write a file or a log and it will fail.  

Step two, inodes:  

```
df -i /
```

Free space with exhausted inodes is a real situation and it wastes a lot of time. Every small file takes an inode, and when the count is gone you cannot create a new file.  

Step three, memory:  

```
free -h
```

The number that matters is `available`, not `free`. If `available` is near zero the system is using swap or is about to start killing processes.  

Step four, load:  

```
top -bn1 | head -6
```

Look at `load average` and compare it with the number of CPU cores. Look at the `wa` column: if it is high the wait is on the disk, not the CPU.  

Step five, the process itself:  

```
ps -o pid,ppid,stat,cmd -p <PID>
```

If the service is running, make sure the state is not `Z` and not `D`. `D` means waiting on the disk, and that is the one that makes a machine look hung.  

Step six, the service under systemd:  

```
systemctl status servicename
journalctl -u servicename -n 30
```

Those two give you the cause in most cases. The last thirty lines hold the error number and the line where the problem is.  

Step seven, permissions:  

```
id
ls -l path
```

If the message is `Permission denied` the problem is here. Compare the user running the service with the file's owner, and most cases are solved by changing the owner, not the permissions.  

## A full worked diagnosis

Suppose a service is down and refuses to come up. Down the ladder in order.  

```
df -h /
```

Real output:  

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       504G   13G  492G   3% /
```

There is space, so that step is settled.  

```
df -i /
```

```
Filesystem       Inodes  IUsed    IFree IUse% Mounted on
/dev/root      33554432 263745 33290687    1% /
```

Inodes are healthy too.  

```
free -h
```

```
               total        used        free      shared  buff/cache   available
Mem:           1.9Gi        74Mi       1.5Gi       0.0Ki       362Mi       1.6Gi
Swap:             0B         0B          0B
```

Available memory is 1.6 gigabytes, so there is no pressure.  

```
systemctl status servicename
```

In my environment this fails because systemd is not running. Real output:  

```
System has not been booted with systemd as init system (PID 1). Can't operate.
Failed to connect to bus: Host is down
```

On your machine you get the service state and the last lines of its log here, and if the service failed you get `Active: failed` with a line naming the reason. I have not seen that output with my own eyes, so I will not make it up for you.  

```
journalctl -u servicename -n 30
```

In my environment:  

```
No journal files were found.
-- No entries --
```

On your machine the cause shows up here in most cases. The most common cause at this point is a config file with a wrong line, a path that does not exist, or a service user that cannot read its own file.  

The next step is to read the general system log:  

```
tail -3 /var/log/dpkg.log
```

Real output:  

```
2026-12-12 03:07:56 trigproc man-db:amd64 2.10.2-1 <none>
2026-12-12 03:07:56 status half-configured man-db:amd64 2.10.2-1
2026-12-12 03:07:56 status installed man-db:amd64 2.10.2-1
```

That file records every install and update, and if the problem started after an update this is the first place to look.  

What this proves: the ladder lets you rule out four possibilities with four commands, and whatever is left is the real problem. Not a guess.  

## Wrong ideas

There is an idea that a restart fixes the problem. It does fix it in many cases, but it erases the evidence. Write down what you saw before the restart or the problem comes back with no explanation.  

Another idea is that the problem is always permissions. `Permission denied` is the clearest message Linux gives, so people start there. In truth it is the last step of the ladder, not the first.  

## One last thing

If you forget every command, remember the order: space, then inodes, then memory, then load, then the process, then the service, then permissions. Seven questions that settle most Linux problems you will meet, and each one is a single command.  
