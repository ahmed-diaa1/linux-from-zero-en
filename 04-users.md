# 4 Users and sudo: who you are on this system

Linux has been a multi-user system from its first day, and that is not a historical detail, it is the whole design. Every file has an owner, every process runs under a user name, and permissions are calculated from that identity.  

There is one special user called **root** and its number is 0. Root is not an ordinary user with extra permissions, root is the user nothing can refuse. If root types a wrong command the system does not say you are not allowed, it says done. That is exactly where the disasters you hear about come from.  

Between root and the ordinary user there is a layer called **sudo**, which lets a particular user run one command with root's power after typing their own password and logs the operation. The idea is that you take the power for a moment, not for the whole job.  

## The files that define users

| File | What is in it |
|---|---|
| `/etc/passwd` | every user's name, number, group, home directory and shell |
| `/etc/shadow` | the encrypted passwords, readable by root only |
| `/etc/group` | the groups and their members |

`/etc/passwd` has a slightly misleading name because it does not actually hold passwords. The second field has the letter `x`, meaning look in shadow. The reason is that this file has to be readable by everyone, because many programs need to know user names and numbers, while passwords must not be readable by everyone.  

Lines in `/etc/passwd` have seven fields separated by colons: name, password, UID, GID, description, home directory, and the default shell.  

## SUID: the bit that lets a command run as someone else

You will notice `/usr/bin/passwd` has permissions `-rwsr-xr-x` with an `s` where the owner's `x` should be. That letter is **SUID**, and it means the file runs with the permissions of its owner, not of the person who ran it.  

That is necessary here: `passwd` edits `/etc/shadow`, and only root can write that file. So how does an ordinary user change their own password? Because `passwd` is owned by root and carries SUID, so it runs with root's power, and the program itself checks that you are only changing your own password.  

The trouble is that SUID is the most common source of privilege escalation on Linux. Any program with SUID and a bug can have that bug executed with root's power. That is why the first thing anyone does when they examine a Linux box is:  

```
find / -perm -4000 -type f 2>/dev/null
```

That finds every file on the system with SUID set, and if you find one you do not recognise, something is worth a look.  

## The difference between su and sudo

`su` switches you to another user and asks for that user's password. `sudo` runs one command as another user and asks for your password. The difference is fundamental: `sudo` grants a narrow power for a short time and logs who did what, while `su` gives you a whole shell under another name with no clear record.  

## The lab

### Step 1: know your identity in full

```
whoami
id
groups
```

`whoami` prints the user name. `id` prints the number and the groups. `groups` prints just the group names.  

Real output:  

```
sandbox
uid=1000(sandbox) gid=1000(sandbox) groups=1000(sandbox)
sandbox
```

The second line is the important one: `uid=1000` is your number, `gid=1000` your primary group, and `groups` lists every group you belong to. On my box there is one group only.  

What this proves: your identity on the system is the number, not the name. The name is a label, and permissions are calculated from those numbers.  

What will differ on your machine: the name and the numbers. The first ordinary user on Ubuntu usually gets 1000.  

### Step 2: read your own line in the user file

```
grep "^$(whoami):" /etc/passwd
```

`grep` searches a pattern in the file, the `^` sign means start of line, and `$(whoami)` is replaced with your name before the command runs.  

Real output:  

```
sandbox:x:1000:1000::/home/sandbox:/bin/bash
```

The fields in order: the name `sandbox`, the password `x` meaning look in shadow, UID `1000`, GID `1000`, an empty description, the home directory `/home/sandbox`, and the default shell `/bin/bash`.  

What this proves: every field in that line explains behaviour you have already seen. The default shell is why opening a terminal gives you bash, and the home directory is what `~` points at.  

What will differ on your machine: your name, your numbers, and possibly the shell if you use zsh for example.  

### Step 3: see what you cannot reach

```
head -1 /etc/shadow
```

Real output:  

```
head: cannot open '/etc/shadow' for reading: Permission denied
```

That file is `640`, owned by root with the group `shadow`, and you are in neither, so the read is refused. As root you would read it, and you would find the encrypted passwords with a last-change date and expiry dates on each line.  

What this proves: the split between `passwd` and `shadow` is not tidiness, it is the line between ordinary information and a secret. If someone has read access to `/etc/shadow`, treat every password on that machine as at risk even though they are hashed.  

### Step 4: find out who may use sudo

```
getent group sudo
ls -l /etc/sudoers
```

`getent` reads from the system's database, and on Ubuntu the `sudo` group is the one that carries the power.  

Real output:  

```
sudo:x:27:
-r--r----- 1 root root 1671 Aug  3  2022 /etc/sudoers
```

The first line says the group exists, its number is 27, and what follows the last colon is its members, here none. So on the machine I ran this on, no ordinary user can use `sudo`.  

The second line is the config file itself at `440`: read for the owner and the group, no write for anyone. That is deliberate, a wrong edit here can lock you out of your own machine.  

What this proves: `sudo` is not a right every user gets, it is membership in a group, and the file that defines it is protected even from root without a deliberate step.  

What will differ on your machine: you will usually find your own name in that group, because Ubuntu puts the first user in it.  

### Step 5: look at a program that carries SUID

```
ls -l /usr/bin/passwd /usr/bin/sudo
```

Real output:  

```
-rwsr-xr-x 1 root root  59976 Feb  6  2024 /usr/bin/passwd
-rwsr-xr-x 1 root root 232416 Mar  2  2026 /usr/bin/sudo
```

The `s` where the owner's `x` belongs is SUID. Both files are owned by root, so any user who runs them runs them with root's power, and the program itself decides what to do with it.  

What this proves: `sudo` itself is a program with SUID, and that is the trick that lets it raise your power after it verifies your password. There is no magic, there is a file with a special permission and a program that checks.  

What will differ on your machine: the size and the date. The `s` stays.  

### Step 6: search for every SUID file on your machine

```
find / -perm -4000 -type f 2>/dev/null
```

`find` walks the whole tree, `-perm -4000` means files carrying the SUID bit, `-type f` means regular files, and `2>/dev/null` throws away the error messages from directories you cannot enter.  

Real output, on my box, is a list of the usual system files like `/usr/bin/passwd`, `/usr/bin/sudo`, `/usr/bin/mount` and `/usr/bin/su`. I did not paste it in full because the list differs between distributions and what matters is that you know how to read it.  

What this proves: this is the first security check on any Linux machine. The rule is simple, every file in that list should have a reason you know. Find one you cannot explain and that is the first question you ask.  

What will differ on your machine: the list itself. A desktop will have fewer than a server, and a server with extra software will have more.  

## The thing that annoys me

People use `sudo` for everything and think that is working properly. The result is that every command became root and every file it created is owned by root, and a week later they have directories they cannot write to, so they use `sudo` even more. The fix is to use `sudo` for the commands that genuinely need it and work as yourself for the rest.  
