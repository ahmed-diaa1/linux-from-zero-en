# 7 Storage and disks: where the space goes

Everything in Linux is a file, including the disk. The disk is handled as a **block device** like `/dev/vda`, a **filesystem** gets laid on top of it and that is what organises files, directories and names, and then it is attached into the tree at a point called a **mount point**.  

That is why the same disk has two different paths. `/dev/vda` is the device itself and `/` is the place you see in the tree, and they are not the same thing.  

## The difference between df and du

`df` reads from the filesystem itself. It asks the kernel how many blocks are free and how many are used, so the answer is fast and accurate from the disk's point of view.  

`du` walks the files one by one and adds up their sizes, so it is slow, and over the long run it is what tells you who is eating the space.  

The difference shows up in a famous case. You delete a big file and `df` still says the space was not freed. The cause is a process still holding the file open: the delete removed the name but the space stays reserved until the process closes the file. `du` will not see the file because it has no name, and `df` keeps showing the space as taken. This one makes people lose their minds.  

## The inode

Every file has a number called an **inode**, and that number is the file itself while the names are just references to it.  

The trouble is that inodes are finite. On a filesystem with millions of tiny files you can hit the inode limit before you hit the space limit. Then `df -h` says there is free space and you cannot create a file. The answer is to look at `df -i`.  

## The lab

### Step 1: check the space on the root disk

```
df -h /
```

`df` lists filesystems, `-h` gives readable units, and `/` picks the one you want.  

Real output:  

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       504G   13G  492G   3% /
```

Read the columns: `Size` the total, `Used` what is taken, `Avail` what is available to an ordinary user, `Use%` the percentage, and `Mounted on` the mount point.  

What this proves: there is one root disk of 504 gigabytes with 492 free, and the percentage is 3.  

What will differ on your machine: the numbers and the device name. You may see `/dev/sda1` or `/dev/nvme0n1p2`.  

### Step 2: check the inodes

```
df -i /
```

`-i` shows inodes instead of space.  

Real output:  

```
Filesystem       Inodes  IUsed    IFree IUse% Mounted on
/dev/root      33554432 263745 33290687    1% /
```

What this proves: this disk has about 33 million inodes with a quarter of a million used, so even if space runs out first there is plenty of room for names.  

What will differ on your machine: the numbers. On systems with millions of small files, like a mail server or a machine running containers, `IUse%` can reach 100 while you still have free space.  

### Step 3: find the real device behind the path

```
lsblk /dev/vda
findmnt -no SOURCE,TARGET,FSTYPE /
```

`lsblk` shows block devices as a tree, and `findmnt` shows current mount points, where `-n` drops the header and `-o` picks the columns.  

Real output:  

```
NAME MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda  254:0    0  512G  0 disk /
```

```
/dev/vda / ext4
```

What this proves: the device `/dev/vda` is 512 gigabytes and of type disk, the filesystem on it is `ext4`, and it is attached at `/`.  

Notice the difference between 512 and 504. That is not an error: `lsblk` measures the raw device and `df` measures what is available after the filesystem reserved its own part.  

What will differ on your machine: the device name and the filesystem type, which may be `/dev/nvme0n1p2` and `xfs`.  

### Step 4: find out what is eating the space

```
du -sh /usr/share/doc
```

`du` adds up a directory's size, `-s` shows the total instead of every file, and `-h` gives readable units.  

Real output:  

```
31M	/usr/share/doc
```

What this proves: `du` counts from the files themselves, which is why it takes time on big directories, and `-s` is what lets you compare directories against each other.  

What will differ on your machine: the number. Try it on `/var/log` and `/var/cache/apt` and you get different numbers.  

### Step 5: read the full detail of one file

```
stat /etc/hostname
```

`stat` shows all of a file's metadata.  

Real output:  

```
  File: /etc/hostname
  Size: 22        	Blocks: 8          IO Block: 4096   regular file
Device: fe00h/65024d	Inode: 2545        Links: 1
Access: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2026-02-17 06:52:38.000000000 +0200
Modify: 2026-02-17 06:52:38.000000000 +0200
Change: 2026-12-14 14:41:57.508740958 +0200
 Birth: 2026-12-14 14:41:57.508740958 +0200
```

The fields worth your attention: `Size` in bytes, `Inode` the number chapter 2 talked about, `Links` the number of names pointing at the file, `Access` on the fourth line is the permissions, `Uid` and `Gid` the owner and group, and then four dates.  

The dates are not the same thing, and that is what confuses people. `Access` is the last read, `Modify` the last change to the content, `Change` the last change to metadata such as permissions, and `Birth` when the file was created.  

What this proves: a file is not just content. It carries a lot of metadata and each piece has its own time, which is why investigating an incident can lean on these dates.  

What will differ on your machine: the numbers and the dates.  

### Step 6: watch the space change over time

```
df -h / | tail -1
```

`tail -1` shows only the last line.  

Real output:  

```
/dev/root       504G   13G  492G   3% /
```

Now create a big file and watch the number move:  

```
dd if=/dev/zero of=/tmp/lab/big bs=1M count=200
df -h / | tail -1
rm /tmp/lab/big
df -h / | tail -1
```

`dd` copies blocks, `if=/dev/zero` is an endless source of zeros, `of` is the target file, `bs=1M` the block size, and `count=200` the number of blocks, so 200 megabytes.  

I did not run this one on my box because I do not want to fill a disk that is not mine, so I will not hand you output for it. Try it on your own `/tmp` and watch the number drop by 200 megabytes and come back after the `rm`.  

What this proves: the space is counted by the filesystem, not by the files, which is why `df` answers instantly.  

## Something that happens every month

A server stops dead and the message says the disk is full. First command is `df -h`. If there is free space the problem is inodes, which is `df -i`. If both are fine then a deleted file is still open, and `lsof +L1` shows files that were removed and are still open. Most of the time it is a log file that someone opened and nobody closed.  
