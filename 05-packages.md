# 5 Packages and PATH: how programs get onto the machine

Nobody builds every program from source on their own machine. That was the old way and it still exists, but it is not the default. The default is to take the program already built and tested from a **repository**, and the tool that deals with it is the **package manager**.  

On Ubuntu and Debian that tool is `apt` and the files themselves are **packages** ending in `.deb`. On Fedora and RHEL the tool is `dnf` and the files end in `.rpm`.  

A package is not just an executable. It is a compressed file holding the program and also a list of what the program needs to run. The database that records all of this on the machine is `dpkg`, which is why `dpkg` knows every installed package, when it was installed, and which files came with it.  

## A repository is not one server

`/etc/apt/sources.list` and the directory `/etc/apt/sources.list.d` hold the addresses of the repositories `apt` asks. When you type `apt update` it reads the package list from every repository and saves it locally. When you type `apt install` it compares what you have against that list and downloads what is missing.  

The difference between `update` and `upgrade` confuses people. `update` refreshes the list of available packages and installs nothing. `upgrade` actually installs the new versions. Run `upgrade` without `update` and you install old versions, because your list is old.  

## PATH, the thing that explains everything

When you type `ls` the shell does not search the whole machine for the file. It searches a list of directories called `PATH`, walks them in order, and the first executable it finds with that name is what runs.  

That order is not a detail. If the same name exists in two directories, the first one in the list wins, which is what lets anyone drop a program into a directory early in the list and have it run instead of the original. The name for that trick is **PATH hijacking** and it is the first thing anyone auditing a machine looks for.  

## The lab

### Step 1: see how the shell finds a command

```
type -a ls
which ls
```

`type -a` shows every location holding a command with that name, and `which` shows only the first.  

Real output:  

```
ls is /usr/bin/ls
ls is /bin/ls
/usr/bin/ls
```

The first two lines say two paths hold `ls`. That is not an error: `/bin` became a symlink to `/usr/bin` on modern distributions, so the file is one and both paths reach it.  

What this proves: the search walks the list in order and the first hit wins, and the file you see can have more than one name.  

What will differ on your machine: the paths. On an older distribution you will see `/bin/ls` first.  

### Step 2: find the size of the search list

```
echo "$PATH" | tr ':' '\n' | wc -l
```

`echo` prints the variable's value, `tr ':' '\n'` turns each colon into a line break so you can see each path on its own line, and `wc -l` counts the lines.  

Real output, on my box:  

```
12
```

So the shell searches 12 directories before it tells you the command does not exist.  

What this proves: `PATH` is an ordered list, not a single path, and every directory in it gets a chance to beat the ones after it.  

What will differ on your machine: the count. Yours might be 8 or 20 depending on the distribution and what you installed.  

### Step 3: see how many programs the machine holds

```
ls /usr/bin | wc -l
```

Real output:  

```
1826
```

What this proves: the machine holds thousands of commands, which is why the shell cannot search the whole tree every time. That short list is what makes typing in a terminal fast.  

What will differ on your machine: the count. A clean server has fewer, a machine with development tools has more.  

### Step 4: check the package manager version

```
apt --version
```

Real output:  

```
apt 2.4.14 (amd64)
```

What this proves: `apt` is itself a program installed on the machine like any other package, and the version you have decides which options are available to you.  

What will differ on your machine: the number. The shape is what matters.  

### Step 5: check a program's version and where it came from

```
apt-cache policy bash
```

`apt-cache` reads the local database without downloading anything, and `policy` shows the installed version, the available version, and the repository it comes from.  

Real output:  

```
bash:
  Installed: 5.1-6ubuntu1.1
  Candidate: 5.1-6ubuntu1.1
  Version table:
 *** 5.1-6ubuntu1.1 100
        100 /var/lib/dpkg/status
```

`Installed` is what is on the machine. `Candidate` is what you would get if you ran `install`. If the two are the same number you are on the newest version in your list.  

What this proves: `apt` can answer without downloading the file, because the data is all local.  

What will differ on your machine: the number and the repository. If your list is old, `Candidate` will be older than what the repository actually holds.  

### Step 6: read the list of installed packages

```
dpkg -l | sed -n '4,7p'
```

`dpkg -l` lists every package, and `sed -n '4,7p'` prints lines four to seven only, because the first three are a header.  

Real output:  

```
||/ Name                                      Version                                     Architecture Description
+++-=========================================-===========================================-============-================================================================================
ii  acl                                       2.3.1-1                                     amd64        access control list - utilities
ii  adduser                                   3.118ubuntu5                                all          add and remove users and groups
```

The two letters `ii` at the start mean the package is installed and configured. Find `rc` and the package was removed while its old files are still there.  

What this proves: the machine keeps a full record of every package, its version and its architecture, and that record is the first place to look when you need to know where a program came from.  

What will differ on your machine: the list itself.  

### Step 7: look at a program that runs under more than one version

```
ls -l /usr/bin/awk /usr/bin/vi
```

Real output:  

```
lrwxrwxrwx 1 root root 21 Feb 17  2026 /usr/bin/awk -> /etc/alternatives/awk
lrwxrwxrwx 1 root root 20 Dec 12 05:06 /usr/bin/vi -> /etc/alternatives/vi
```

Both are symlinks pointing into the `alternatives` directory. That system lets you install more than one program offering the same command and choose which one answers to the shared name.  

What this proves: the command name is not always the program. It can be a shared name and the system routes it to the version you picked.  

## A note from the work

Before you install any package on a running server, ask two questions. What will it bring with it, and what will it remove. `apt install` tells you both before you confirm, and `apt remove` can remove packages you still need without you noticing. That is why `apt-mark` exists: it marks a package as manually installed and stops the automatic removal.  
