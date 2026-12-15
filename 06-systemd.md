# 6 Services and systemd: who runs the things in the background

When the machine boots the first thing that starts is process number 1. It is responsible for starting everything else, watching it, and stopping it. That program is the **init system**, and on most modern distributions it is called **systemd**.  

Before systemd there were simpler systems like SysVinit, which read long shell scripts in order. systemd works with things called **units**. Every unit is a file describing one thing: a service, a mount point, a timer, or a socket.  

## Unit types

| Extension | Meaning |
|---|---|
| `.service` | a service that starts and stays running |
| `.socket` | a socket waiting for a connection that starts the service when it arrives |
| `.timer` | a timer that runs something at a set time |
| `.mount` | a mount point for a disk |
| `.target` | a group of units bundled together |

The most common file is `.service` and it is the one you will deal with most.  

## Why start is not the same as enable

This is the most confusing point for people. `systemctl start` starts the service now and does not make it start after a reboot. `systemctl enable` makes it start automatically after a reboot and does not start it now. If you want both, type both commands or use `--now`.  

The same applies to stopping. `stop` stops it now. `disable` removes it from automatic start. And `mask` makes it impossible to start even if something else tries, which is stronger than `disable` and is what you need when you want a service gone for good.  

## How a unit is described

A unit file has sections. `[Unit]` holds the description, dependencies and ordering. `[Service]` holds the command to run, its type, restart settings and permissions. `[Install]` holds what happens when you enable it.  

These sections are not decoration. `After` and `Requires` in `[Unit]` are what decide ordering. `Restart=always` in `[Service]` is what brings the service back when it falls over. `WantedBy` in `[Install]` decides when it starts automatically.  

## The lab

### Step 1: check the systemd version on your machine

```
systemctl --version | head -1
```

Real output:  

```
systemd 249 (249.11-0ubuntu3.17)
```

What this proves: systemd is installed on the machine as a program, and the version decides the available options and the default behaviour.  

What will differ on your machine: the number.  

### Step 2: try asking systemd about system state

```
systemctl status
```

In my environment this command fails, and this is its real output:  

```
System has not been booted with systemd as init system (PID 1). Can't operate.
Failed to connect to bus: Host is down
```

The reason is that process number 1 in the environment I ran on is not systemd, so there is no **bus** to answer the command.  

What this proves: `systemctl` is not a program that reads files. It is a client talking to another service called `systemd` over a channel called D-Bus. If that service is not running the command fails even though the files are all there.  

What will differ on your machine: on your box systemd is PID 1, so the command returns a table with the system state and any failed units. I did not see that output with my own eyes, so I will not make it up for you.  

### Step 3: look at the unit files on disk

```
ls /lib/systemd/system/*.service | head -4
```

Real output:  

```
/lib/systemd/system/ModemManager.service
/lib/systemd/system/apparmor.service
/lib/systemd/system/apport-autoreport.service
/lib/systemd/system/apport-forward@.service
```

What this proves: units are text files on disk. There is no magic. systemd starts them and you can read and understand them.  

A name containing `@` means the unit is a **template**: it runs as more than one instance and each instance takes an argument in its name.  

What will differ on your machine: the list. Your machine has more or fewer services depending on what is installed.  

### Step 4: read a real unit from the top

```
sed -n '1,25p' /lib/systemd/system/systemd-timesyncd.service
```

`sed -n` prints a chosen range of lines, here the first to the twenty-fifth so you see the whole `[Unit]` section.  

Real output, trimmed to the parts that matter:  

```
[Unit]
Description=Network Time Synchronization
Documentation=man:systemd-timesyncd.service(8)
ConditionVirtualization=!container
DefaultDependencies=no
After=systemd-sysusers.service
Before=time-set.target sysinit.target shutdown.target
Conflicts=shutdown.target
Wants=time-set.target

[Service]
ExecStart=!!/lib/systemd/systemd-timesyncd
Restart=always
RestartSec=0
User=systemd-timesync
WatchdogSec=3min
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=sysinit.target
Alias=dbus-org.freedesktop.timesync1.service
```

Read each line as a sentence. `Description` is its name. `After` says start after this unit. `Before` says start before those units. `Conflicts` says if this one runs the other must stop. `Wants` is a soft dependency, meaning if the wanted unit fails this one carries on.  

In `[Service]`, `ExecStart` is the command that runs. `Restart=always` brings it back if it falls. `User` runs it as a limited user rather than root. And `ProtectSystem=strict`, `ProtectHome=yes` and `PrivateTmp=yes` isolate the service from the rest of the system.  

What this proves: hardening in systemd is written in the same file that starts the service, not somewhere separate, and those lines are the difference between an exposed service and an isolated one.  

What will differ on your machine: the content of the unit you read. The shape and the sections are the same.  

### Step 5: find out when the unit starts automatically

```
systemctl is-enabled ssh
```

In my environment the real output is:  

```
Failed to get unit file state for ssh.service: No such file or directory
```

The message is not about permissions. It says the unit file does not exist at all, so `is-enabled` found nothing to read.  

What this proves: `is-enabled` asks about the **enabled** state, not the running state, and that is completely different from `is-active`, which asks whether it is running right now.  

What will differ on your machine: if ssh is installed you get `enabled` or `disabled`, and if it is not you get a message like the one above.  

### Step 6: read the system logs

```
journalctl -n 3
```

`-n 3` shows the last three lines. Real output, in my environment:  

```
No journal files were found.
-- No entries --
```

The reason is that the journal is written by systemd-journald, and if systemd is not running nothing gets written.  

What this proves: the journal is not a plain text file. It is a database written by a service, which is why the log stops when the service stops.  

What will differ on your machine: you will get lines with a timestamp, the unit name and the message. `journalctl -u unitname` filters to one service, `journalctl -b` shows only the current boot, and `journalctl -p err` shows errors only.  

### Step 7: look at the units you changed

```
ls /etc/systemd/system | head -5
```

Real output:  

```
dbus-fi.w1.wpa_supplicant1.service
dbus-org.freedesktop.Avahi.service
dbus-org.freedesktop.ModemManager1.service
dbus-org.freedesktop.resolve1.service
dbus-org.freedesktop.timesync1.service
```

What this proves: there is a difference between the two directories. `/lib/systemd/system` holds the units that come with packages, and `/etc/systemd/system` holds the ones you edited or wrote yourself. What is in `/etc` beats what is in `/lib` when the name is the same.  

What will differ on your machine: the content. The rule is the same on any distribution.  

## Something that matters at work

When a service refuses to come up, do not start by editing the unit file. Start with `systemctl status` and then `journalctl -u` in that order. The first three lines of the log name the cause in most cases, and the file gets edited after you know the cause, not before.  
