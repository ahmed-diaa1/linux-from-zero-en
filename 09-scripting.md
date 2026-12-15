# 9 bash scripts and cron: making the machine work while you sleep

A script is a text file holding commands that run in order. There is no magic: the shell reads the file line by line and runs it exactly as if you were typing in the terminal.  

The difference between a script and a command you type by hand is that a script runs again in the same shape, and that is its whole value. You record the steps once and repeat them forever.  

## The first line of any script

```
#!/bin/bash
```

That line is called the **shebang**. It tells the system which interpreter runs the file. Without it the system uses the default shell, which may be different.  

## Variables and quoting

```
NAME="Ahmed"
echo "$NAME"
```

A variable is set with no spaces around the `=`. The quotes around `$NAME` matter: without them a value containing a space gets split into two words, and that is one of the mistakes that eats a lot of time.  

## The set -euo pipefail line

This is the most important line in any script you trust. `-e` makes the script stop at the first command that fails. `-u` makes any undefined variable an error. `-o pipefail` makes a failure in any part of a pipe show up.  

Without them the script carries on after a failure and makes decisions on incomplete data, which is worse than stopping.  

## cron

`cron` is a service that runs commands at repeating times, and its table is a file with one line per job. Every line has five time fields followed by the command.  

| Field | Meaning |
|---|---|
| first | minute, 0 to 59 |
| second | hour, 0 to 23 |
| third | day of month, 1 to 31 |
| fourth | month, 1 to 12 |
| fifth | day of week, 0 to 7, Sunday is 0 or 7 |

An example line that runs every day at half past three in the morning:  

```
30 3 * * * /home/ahmed/backup.sh >> /var/log/backup.log 2>&1
```

The star means every value, and the redirection at the end matters because it lets you see the result later. Leave it out and the message goes to local mail that nobody reads.  

`crontab -e` opens your table for editing and `crontab -l` shows it. Many systems also have `/etc/cron.daily` and `/etc/cron.hourly` directories that run automatically without you writing a line.  

## The lab

### Step 1: write your first script

```
mkdir -p /tmp/lab
cd /tmp/lab
printf '#!/bin/bash\nfor n in 1 2 3; do echo "count $n"; done\n' > hello.sh
chmod +x hello.sh
./hello.sh
ls -l hello.sh
```

`printf` writes the script's content, `chmod +x` makes the file executable, and `./` means run the file in the current directory.  

Real output:  

```
count 1
count 2
count 3
-rwxr-xr-x 1 sandbox sandbox 53 Dec 15 06:01 hello.sh
```

What this proves: the script is an ordinary text file, and what makes it run is the execute bit, not the extension. Remove the `x` and you get `Permission denied` even though the file is fine.  

What will differ on your machine: the size and the date.  

### Step 2: write a script that does something useful

```
cat > backup.sh <<'IN'
#!/bin/bash
set -euo pipefail
SRC="${1:?usage: backup.sh <dir>}"
OUT="/tmp/lab/backup-$(date +%Y%m%d).tar.gz"
tar czf "$OUT" -C "$(dirname "$SRC")" "$(basename "$SRC")"
echo "wrote $OUT ($(du -h "$OUT" | cut -f1))"
IN
chmod +x backup.sh
./backup.sh /tmp/lab
ls -l backup-*.tar.gz
```

The script takes a directory. `${1:?...}` prints a message and stops if the argument is missing. `date +%Y%m%d` puts the date in the file name so every day gets its own file. `tar czf` compresses. `-C` changes directory before archiving so the paths inside the archive are relative. And `du -h` measures the size.  

Real output:  

```
wrote /tmp/lab/backup-20261215.tar.gz (4.0K)
-rw-r--r-- 1 sandbox sandbox 923 Dec 15 06:01 backup-20261215.tar.gz
```

What this proves: the script runs with no intervention, the name changes by itself each day, and `du` says 4 kilobytes because it rounds to the nearest unit while `ls` says 923 bytes exactly.  

What will differ on your machine: the date and the numbers.  

### Step 3: run the script with no argument

```
./backup.sh
echo "rc=$?"
```

`${1:?}` is what stops execution, and the message that appears comes from the script itself.  

Real output:  

```
./backup.sh: line 3: 1: usage: backup.sh <dir>
rc=1
```

What this proves: a script that defends itself fails loudly. Without that guard it would have compressed the current directory and handed you an archive you did not want. The `1` is the exit code that `cron` or any other tool will see.  

### Step 4: understand when variables carry over

```
MYVAR=hello
echo "MYVAR is $MYVAR"
export MYVAR
bash -c 'echo "in child: $MYVAR"'
```

`MYVAR=hello` defines a variable in the current shell only. `export` makes it carry over to processes started from you. `bash -c` runs a new shell, which is the child process.  

Real output:  

```
MYVAR is hello
in child: hello
```

Now try removing `export` and running that last line again: the variable is empty in the child.  

What this proves: a variable is not inherited automatically, it needs `export` for child processes to see it. That is the cause of the famous cron problem where a script works in your terminal and fails in the schedule, because `cron` runs it with a smaller environment holding fewer variables.  

### Step 5: look at the ready-made cron directories

```
ls /etc/cron.daily
```

Real output:  

```
apport
apt-compat
dpkg
google-chrome
```

What this proves: there are jobs already scheduled that run daily without anyone writing a line. Every file in that directory runs once a day, which is a simple way to add a job without touching `crontab`.  

What will differ on your machine: the list.  

### Step 6: know that cron is not in every environment

```
crontab -l
```

Real output, in my environment:  

```
crontab: command not found
```

What this proves: `cron` is a separate service, not part of the base system. On many distributions you install it yourself, and when it is not installed the command itself does not exist.  

I did not run `crontab -e` and I have not seen a working table on my box, so I have no real output to show you for it. On yours you get a file opened in an editor where you write a line like the one above.  

## Something that makes a difference

Before you put any script in cron, run it from an empty directory with a clean environment:  

```
env -i /bin/bash --noprofile --norc ./script.sh
```

If it works like that it will work in cron. If it fails, you are relying on variables from your session that `cron` will never see.  
