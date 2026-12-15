# 2 Permissions and ownership: who is allowed to do what

In Linux every file has an owner and a group, and every file has three sets of permissions: for the owner, for members of the group, and for everyone else. The model is simple and that simplicity is why Linux has its reputation for security. The rule is clear and everything obeys it, down to device files.  

The permissions are three:  

| Letter | On a file | On a directory |
|---|---|---|
| `r` | read the content | list the names inside |
| `w` | change the content | create and delete files inside |
| `x` | run it as a program | enter the directory and reach what is inside |

The difference between a file and a directory matters. `w` on a directory does not mean you edit the files in it, it means you add and remove names inside it. And `x` on a directory does not mean running it, it means being allowed to pass through it. Try entering a directory without `x` once and you understand the difference in a second.  

## How to read them

Take `-rw-r--r--`. The first character is the file type, then three triplets: `rw-` for the owner, `r--` for the group, `r--` for everyone else.  

Each triplet has a number: `r` is 4, `w` is 2, `x` is 1. So `rw-` is 6, `r--` is 4, and `r-x` is 5. Which gives us:  

- `644` means `rw-r--r--`, the usual permission for a text file
- `755` means `rwxr-xr-x`, the usual one for a program or a directory
- `600` means `rw-------`, you alone

`chmod` changes permissions, `chown` changes the owner, `chgrp` changes the group, and `umask` decides what gets taken away from every new file you create.  

## `chmod 777` is not a fix, it is a delay

This is the thing I see most in people learning. They hit `Permission denied`, type `chmod 777`, the command passes, and then they forget it. `777` means any user on the machine can read, edit and run the file. If that file is a config holding a password, you have written the password on the street door.  

The truth is that in most cases the permissions were never the problem. The file is owned by the wrong user. The fix there is `chown`, not `chmod`. If the app runs as `www-data` and the file is owned by root, you change the owner, you do not open the file to the world.  

## Deleting is not what you think

Deleting a file does not need write permission on the file. Deleting depends on write permission on the directory that holds it, because deleting removes the name from the directory. That is why any user can delete their own file in `/tmp` even though `/tmp` is owned by root, and cannot delete someone else's file because of the sticky bit. This one explains the puzzle people hit constantly: why did my read-only file get deleted.  

## The lab

### Step 1: read the permissions on a real file

```
mkdir -p /tmp/lab
cd /tmp/lab
printf 'first line\nsecond line\nthird line\n' > notes.txt
ls -l notes.txt
```

Real output:  

```
-rw-r--r-- 1 sandbox sandbox 34 Dec 15 06:01 notes.txt
```

Read it in order: `-` a regular file, `rw-` the owner reads and writes but does not execute, `r--` the group reads only, `r--` everyone else reads only. The owner is `sandbox`, the group is `sandbox`, the size is 34 bytes.  

What this proves: the file you made yourself got default permissions that let everybody read it. The cause is `umask`, and that is the next step.  

What will differ on your machine: the owner name and the date.  

### Step 2: find out where the default permissions came from

```
umask
```

Real output:  

```
0022
```

`umask` is not permissions, it is the permissions subtracted. The value 022 means subtract write from the group (2) and write from others (2). A new file starts at 666 by default, so it becomes 666 minus 022, which is 644. A directory starts at 777 and becomes 755.  

Notice the first digit `0` means nothing is subtracted from the owner.  

What this proves: the permissions you saw in the last step were not a choice made by `printf`, they are the result of a rule applied to every new file. Change it and the result changes.  

What will differ on your machine: some systems use `0027` or `0077`, and `0022` is the most common.  

### Step 3: change the permissions and watch the difference

```
chmod 600 notes.txt
ls -l notes.txt
chmod 644 notes.txt
ls -l notes.txt
```

Real output:  

```
-rw------- 1 sandbox sandbox 34 Dec 15 06:01 notes.txt
-rw-r--r-- 1 sandbox sandbox 34 Dec 15 06:01 notes.txt
```

In the first line the group and other read bits are gone. The file is still 34 bytes and its content did not change, only who can read it.  

Now try the letter form:  

```
chmod u+x notes.txt
ls -l notes.txt
chmod u-x notes.txt
```

`u` is the owner, `g` the group, `o` others, `a` everyone. `+` adds and `-` removes. This form is clearer than numbers when you want to change one bit only.  

What this proves: permissions are metadata about the file, not part of its content, and `chmod` changes them without touching a single byte.  

### Step 4: try to read a file that is not yours

```
head -2 /etc/shadow
ls -l /etc/shadow
```

Real output:  

```
head: cannot open '/etc/shadow' for reading: Permission denied
-rw-r----- 1 root shadow 894 Dec 14 14:39 /etc/shadow
```

The second line explains the first. `/etc/shadow` holds the encrypted passwords of every user on the machine. Its permissions are `640`: the owner root reads and writes, the `shadow` group reads, everyone else nothing. You are not root and not in `shadow`, so the read is refused.  

Compare with `/etc/passwd`:  

```
ls -l /etc/passwd
head -1 /etc/passwd
```

```
-rw-r--r-- 1 root root 1775 Dec 14 14:39 /etc/passwd
root:x:0:0:root:/root:/bin/bash
```

`passwd` is readable by everyone and `shadow` is not. The reason is that `passwd` holds non-secret information about users and the password field in it is just the letter `x`, meaning look in shadow.  

What this proves: this is the whole security model in one example. The two files serve the same purpose, but one of them exposes what must not be exposed, so its permissions were locked down.  

What will differ on your machine: the file size and the number of users. The `640` on shadow is fixed on any sane distribution.  

### Step 5: understand the symlink and the hard link

```
ln -s notes.txt link.txt
ln notes.txt hard.txt
ls -l link.txt
ls -li notes.txt hard.txt
```

`ln -s` creates a symlink, a name pointing at another name's path. `ln` without `-s` creates a hard link, another name for the same file on disk. `-i` shows the inode number, the real identity of the file inside the filesystem.  

Real output:  

```
lrwxrwxrwx 1 sandbox sandbox 9 Dec 15 06:01 link.txt -> notes.txt
264115 -rw-r--r-- 2 sandbox sandbox 34 Dec 15 06:01 hard.txt
264115 -rw-r--r-- 2 sandbox sandbox 34 Dec 15 06:01 notes.txt
```

The first line starts with `l` and shows `rwxrwxrwx` because the link itself has no meaningful permissions; the permissions that actually govern access are the target's. The arrow `->` shows the target.  

The other two lines share the inode number 264115, which means they are one file on disk with two names. Notice the `2` after the permissions: the hard link count is now two. Delete `notes.txt` and the content stays available as `hard.txt`, because deleting removes a name, not a file.  

As for `link.txt`, delete `notes.txt` and it stays as a link pointing at something that no longer exists, which is called a dangling link.  

What this proves: a file name is not the file. The file is the inode and the names point at it. That is also the answer to the puzzle of disk space not freeing after deleting a file: another name still points at it.  

What will differ on your machine: the inode number, always different, and the count after the permissions.  

### Step 6: know the file type before you trust the name

```
file notes.txt /tmp/lab
```

Real output:  

```
notes.txt: ASCII text
/tmp/lab:  directory
```

`file` reads the first bytes of the file and decides the type from the content, not the extension. That matters for security: a file named `image.jpg` can be a script, and `file` will catch it.  

Try this:  

```
printf '#!/bin/bash\necho hi\n' > fake.jpg
file fake.jpg
```

You get `Bourne-Again shell script` even though the name suggests a picture. The extension means nothing to Linux.  

What this proves: the system does not rely on the extension, it relies on content and the execute bit. That is why you check permissions before running anything you downloaded from the internet.  

### Step 7: look at a sensitive config file

```
ls -l /etc/sudoers
getent group sudo
```

Real output:  

```
-r--r----- 1 root root 1671 Aug  3  2022 /etc/sudoers
sudo:x:27:
```

`sudoers` is the file that decides who may use `sudo` and for what. Its permissions are `440`: read for the owner and the group, no write for anyone, and even root cannot write it without changing the permissions first. That is deliberate. A wrong edit to this file can lock you out of your own machine.  

`getent group sudo` shows the members of the `sudo` group, the group that gets that power. Notice it is empty on my box, meaning no ordinary user can use `sudo` in the environment I ran this in. Chapter 4 continues that story.  

What this proves: even root is bound by permissions and sensitive files are read-only. The point is that changing them takes a deliberate step, not that it is impossible.  

## A note from the work

When you see `Permission denied`, ask yourself three questions in order: which user is running the command, who owns the file, and what are the permissions on the directory holding the file. Most cases are answered by the second question, and answering it with `chmod 777` wins you the battle and loses you the machine.  
