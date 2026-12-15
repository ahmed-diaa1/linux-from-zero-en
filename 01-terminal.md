# 1 The terminal and the files: how you talk to the system

Before any command, understand who runs what you type.  

You do not talk to the system directly. You talk to a program called the **shell**, and it reads your line, understands it, and asks the kernel to do it. The screen you type in is the **terminal**, and it is just a window that shows text and takes text. The shell is the brain and the terminal is the window.  

On most Linux distributions the default shell is **bash**. It reads a line, runs it, shows the output, then shows a fresh prompt. That prompt usually ends in `$` if you are a normal user or `#` if you are root.  

## Anatomy of the line you type

Take this line:  

```
ls -l /etc
```

Three parts. `ls` is the **command**, the program you want to run. `-l` is a **flag** or **option** and it changes the command's behaviour; one dash means a single letter shortcut and two dashes `--` mean a full name like `--long`. `/etc` is an **argument**, the thing the command works on, here a directory.  

The shell separates them with spaces, which is why an extra space or a missing one changes the meaning. `ls -l` is one thing and `ls-l` is the name of a program that does not exist, and you get `command not found`.  

## Files and directories

In Linux everything starts from one root called `/`. There is no `C:` and no `D:`, there is one tree. Disks are mounted inside that tree at points called **mount points**; that is chapter 7, but take the idea now: one path for everything.  

The directories worth knowing, and why they exist:  

| Path | What is inside |
|---|---|
| `/etc` | text configuration files that get read and edited |
| `/var` | data that changes constantly, like logs, databases and queues |
| `/home` | user directories, including yours |
| `/tmp` | temporary files, usually wiped on reboot |
| `/usr` | programs and their libraries |
| `/proc` | a fake interface showing kernel and process state as if it were files |
| `/root` | root's directory, and nobody but root gets in |

`/proc` is worth a pause. Nothing real sits on disk under that name. When you read `/proc/meminfo` you are asking the kernel about memory and the kernel generates the text at that moment.  

## Absolute and relative paths

An **absolute** path starts from `/` and works from anywhere, like `/etc/hosts`. A **relative** path starts from where you are now, like `hosts` or `../etc/hosts`.  

Three markers you need. A single dot `.` means the current directory, two dots `..` mean the directory above, and `~` means your own home directory, so `/home/yourname`.  

## Two things people learn late

The first: there is no recycle bin. `rm` removes the name pointing at the file, and when no other name points at it the space is freed. No undo, no trash. I watched someone run `rm -rf` on a whole project folder thinking there was a bin, and it was a long day.  

The second: `/` and `~` are not the same thing. `/` is the root and `~` is your directory. `cd /` takes you to the root and `cd ~` takes you home.  

## The lab

### Step 1: find out who you are and where

```
whoami
pwd
```

`whoami` prints the user you are running as. `pwd` is short for print working directory and prints your current directory.  

Real output, on my box:  

```
sandbox
/home/sandbox
```

The first line is the user name and the second is its full path. Notice the home directory sits under `/home` with the same name.  

What this proves: you are not root, you have a fixed place in the tree, and the shell knows that place and carries it with every command you type.  

What will differ on your machine: the name and the path. Yours will be your user name and usually `/home/yourname`.  

### Step 2: list a directory

```
mkdir /tmp/lab
cd /tmp/lab
ls -la
```

`mkdir` creates a directory. `cd` changes your current directory. `ls` lists contents, `-l` is the long view with detail, and `-a` also shows hidden files, meaning the ones starting with a dot.  

Real output, for a brand new empty directory:  

```
total 8
drwxr-xr-x  2 sandbox sandbox 4096 Dec 15 06:01 .
drwxrwxrwt 29 root    root    4096 Dec 15 06:01 ..
```

The only two lines are `.` and `..`, which means the directory is genuinely empty. `total 8` is the number of blocks reserved for the directory itself, not the size of files inside it.  

What this proves: `-a` showed `.` and `..` and those are real entries in every directory, not a display shortcut.  

What will differ on your machine: the date, the user name and `total`.  

### Step 3: write a file and read its details

```
printf 'first line\nsecond line\nthird line\n' > notes.txt
ls -l notes.txt
cat notes.txt
```

`printf` writes text and `\n` means a new line. The `>` sign sends the output into a file instead of the screen, and replaces the file if it exists. `cat` prints the file's content.  

Real output:  

```
-rw-r--r-- 1 sandbox sandbox 34 Dec 15 06:01 notes.txt
first line
second line
third line
```

Read the `ls -l` line from the left. The first character `-` means a regular file; `d` would mean a directory and `l` a symlink. After it `rw-r--r--` is the permissions, which is the next chapter. The number `1` is the hard link count. `sandbox sandbox` are the owner and the group. `34` is the file size in bytes. Then the date, then the name.  

You can check that size yourself. Each line is its characters plus one newline character, so `first line` is 10 plus newline, `second line` 11 plus newline, `third line` 10 plus newline, and the total is 34.  

What this proves: a file's size in bytes is something you can work out with your own hands, and that is the first exercise in not trusting a number you cannot explain.  

What will differ on your machine: the date and the owner name.  

### Step 4: move with absolute and relative paths

```
cd /etc
pwd
cd ..
pwd
cd ~
pwd
```

The first takes you to `/etc` by an absolute path. The second goes up one level so you land on `/`. The third takes you home.  

Real output:  

```
/etc
/
/home/sandbox
```

What this proves: `..` from `/etc` is `/` because `/etc` sits directly under the root, and `~` brings you home from anywhere.  

Now try this while you are inside `/etc`:  

```
cd hosts
pwd
```

That is a relative path and it works because `hosts` exists inside `/etc`, where you are. Run the same command from `/tmp` and you get `No such file or directory`, which proves the relative path depends on where you are and the absolute one does not.  

### Step 5: read the permissions on the important directories

```
ls -ld /etc /var /home /tmp /usr /proc /root
```

`-d` means show the directory itself, not what is inside it. Without it, `ls` would list the contents of every one of them.  

Real output:  

```
drwxr-xr-x 109 root root 4096 Dec 15 05:56 /etc
drwxr-xr-x   4 root root 4096 Dec 14 14:39 /home
dr-xr-xr-x  77 root root    0 Dec 15 05:56 /proc
drwx------   8 root root 4096 Dec 12 05:07 /root
drwxrwxrwt  29 root root 4096 Dec 15 06:01 /tmp
drwxr-xr-x  14 root root 4096 Dec 14 14:33 /usr
drwxr-xr-x  12 root root 4096 Mar 23  2026 /var
```

Compare three lines. `/root` is `drwx------`, so nobody but root enters it, and `ls /root` as anyone else gives `Permission denied`. `/tmp` is `drwxrwxrwt` and the `t` at the end is the sticky bit, meaning any user can write in that directory but cannot delete someone else's file. `/proc` is `dr-xr-xr-x`, read only, because you do not write kernel state as a file.  

What this proves: permissions are not decoration. They are what stops you reading `/root` and what lets you write in `/tmp`, and the next chapter takes the letters apart.  

What will differ on your machine: the numbers after the permissions, because those are link counts. `/root` stays `drwx------` on any distribution.  

### Step 6: find out how the shell finds a command

```
type ls
type cd
which ls
```

`type` tells you whether that name is a program on disk or a command built into the shell itself. `which` looks through `PATH` for an executable with that name and prints its path.  

Real output:  

```
ls is hashed (/usr/bin/ls)
cd is a shell builtin
/usr/bin/ls
```

The first line says `ls` is a program at `/usr/bin/ls`, and the word `hashed` means the shell cached its location after the first run so it stopped searching every time.  

The second line is the important one. `cd` is not a program on disk at all, it is built into the shell, which is why it cannot run as an executable file and why `which cd` prints nothing useful on some systems. `cd` changes the shell's own directory, and if it were an external program it could not change your parent's directory.  

What this proves: not everything you type is a program. Some commands are part of the shell, and that difference explains behaviour that confuses beginners.  

What will differ on your machine: the path of `ls`. It may be `/bin/ls` on older distributions, because `/bin` became a symlink to `/usr/bin` on modern ones.  

### Step 7: ask the machine itself for help

```
ls --help
```

`--help` shows a quick summary. Real output, the first six lines on my box:  

```
Usage: ls [OPTION]... [FILE]...
List information about the FILEs (the current directory by default)
Sort entries alphabetically if none of -cftuvSUX nor --sort is specified

Mandatory arguments to long options are mandatory for short options too
  -a, --all                  do not ignore entries starting with .
```

There is also `man ls`, which opens the full manual for the command. You move inside it with the arrow keys and leave with `q`. I did not run it on my box because man pages are not installed there, so I will not make up output for it. Try it on yours, and if a long page appears press `/`, type a word you want, like `recursive`, and press Enter.  

What this proves: the machine explains itself. Almost every command has a `--help` or a `man` page, and that is the most accurate reference because it describes what is installed on your machine, not what an old article says.  

## One small habit that saves time

Take this habit from day one. Before you copy a command off the internet, type its name followed by `--help` and read the first ten lines. You will find the flag the article is looking for, and you will also find flags the author never knew about.  
