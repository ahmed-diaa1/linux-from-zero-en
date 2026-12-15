# 8 Text and pipes: getting one thing out of a file in a single line

Every tool in Linux does one small thing, and the power is not in the tool. The power is in joining them together, and that joining is called a **pipe**.  

The `|` sign takes the output of the first command and makes it the input of the second. The second command does not know who came before it, it just reads from standard input like it would read from any file.  

That conversion is called **redirection** and it has four forms you need:  

| Form | Meaning |
|---|---|
| `>` | write the output into a file, replacing what is there |
| `>>` | write the output at the end of the file |
| `2>` | write the errors into a file |
| `<` | take the input from a file |

The `2` in `2>` is the file descriptor number for errors. Descriptor 1 is normal output, which is why `2>&1` means send the errors to the same place as the output. That is what you see written in scripts all the time.  

## The commands you will actually need

`grep` searches for text. `cut` slices columns. `sort` orders. `uniq` drops duplicates. `awk` works on columns with arithmetic. `sed` replaces text. `find` searches for files. `xargs` turns input into command arguments. `tee` writes to a file and the screen at the same time.  

You do not need to memorise them. You need to know which kind of problem each one solves, and the rest comes with use.  

## The lab

### Step 1: prepare a file to work on

```
mkdir -p /tmp/lab
cd /tmp/lab
printf 'first line\nsecond line\nthird line\n' > notes.txt
wc -l notes.txt
wc -c notes.txt
```

`wc` is short for word count, `-l` counts lines and `-c` counts bytes.  

Real output:  

```
3 notes.txt
34 notes.txt
```

What this proves: the file has three lines and 34 bytes, and that number is the same one you saw in `ls -l`.  

### Step 2: add a line and use redirection

```
echo "fourth line" >> notes.txt
wc -l notes.txt
ls /nope 2> err.txt
cat err.txt
```

`>>` appends at the end, `2>` sends errors to a file, and `cat` prints the file.  

Real output:  

```
4 notes.txt
ls: cannot access '/nope': No such file or directory
```

What this proves: `>` writes from the start and `>>` appends, and errors are a separate path from output. Had you written `>` instead of `2>`, the error message would have gone into the file and the normal output would have stayed on the screen.  

### Step 3: search for text

```
grep -c line notes.txt
grep -v second notes.txt
grep -n line notes.txt | head -2
```

`-c` counts the matches, `-v` shows what does not match, and `-n` shows the line number.  

Real output:  

```
4
first line
third line
fourth line
1:first line
2:second line
```

What this proves: `grep` works one line at a time, the output changes with the flag, and `-v` is what lets you exclude noise from a big file.  

### Step 4: sort and drop duplicates

```
printf 'b\na\nc\na\n' > letters.txt
sort letters.txt
sort letters.txt | uniq -c
```

`sort` orders alphabetically and `uniq -c` counts each repeated value.  

Real output:  

```
a
a
b
c
      2 a
      1 b
      1 c
```

What this proves: `uniq` only works on duplicates that sit next to each other, which is why `sort` has to come first. Call `uniq` on an unsorted file and you get a wrong answer without noticing.  

### Step 5: slice columns out of a system file

```
cut -d: -f1 /etc/passwd | head -3
awk -F: '{print $1, $3}' /etc/passwd | head -3
```

`cut` takes a column with a chosen separator, where `-d:` is the separator and `-f1` the first field. `awk` works on columns with more logic, where `-F:` sets the separator and `$1` and `$3` are the first and third columns.  

Real output:  

```
root
daemon
bin
root 0
daemon 1
bin 2
```

What this proves: `/etc/passwd` is columns separated by colons, `cut` is enough for one column, and `awk` earns its place when you want more than one column or arithmetic.  

### Step 6: replace text

```
sed 's/line/LINE/' notes.txt | head -2
```

`sed` edits text in the stream, `s/old/new/` is the substitution, and the substitution happens on the first match in each line only. To replace all of them, put `g` at the end.  

Real output:  

```
first LINE
second LINE
```

What this proves: `sed` does not edit the file, it prints the edited copy to the output. To change the file itself there is `-i`, and that one really writes to disk.  

### Step 7: search for files

```
find /tmp/lab -name '*.txt' -type f | sort
```

`find` walks the tree, `-name` sets the pattern, `-type f` restricts it to files, and `sort` orders the result.  

Real output:  

```
/tmp/lab/err.txt
/tmp/lab/hard.txt
/tmp/lab/letters.txt
/tmp/lab/notes.txt
/tmp/lab/renamed.txt
```

What this proves: `find` works on the files themselves, not their content, and `-type f` matters because without it directories show up in the result.  

### Step 8: turn output into arguments

```
printf 'notes.txt\nletters.txt\n' | xargs wc -l
```

`xargs` takes the input and places it as arguments to the command after it.  

Real output:  

```
 4 notes.txt
 4 letters.txt
 8 total
```

What this proves: `xargs` is the bridge between a command that prints names and a command that takes names as arguments. Without it you would type the command twice.  

### Step 9: know a command's result before you carry on

```
ls notes.txt && echo "exists"
ls missing.txt || echo "missing"
false
echo "rc=$?"
true
echo "rc=$?"
```

`&&` runs the second command if the first succeeded, `||` runs it if the first failed, and `$?` is the exit code of the last command.  

Real output:  

```
notes.txt
exists
ls: cannot access 'missing.txt': No such file or directory
missing
rc=1
rc=0
```

What this proves: every command returns a number. Zero means success and any other number means failure, and that number is what every script is built on.  

### Step 10: write to a file and the screen at the same time

```
cat notes.txt | tee out.txt | wc -l
head -2 out.txt
```

`tee` takes the input, writes it to a file, and prints it to the output.  

Real output:  

```
4
first line
second line
```

What this proves: you can record what passes through a pipe without cutting it, which is very useful while diagnosing because you keep the evidence.  

### Step 11: add numbers from a file

```
printf '10\n20\n30\n' > nums.txt
awk '{s+=$1} END {print "sum=", s}' nums.txt
sort -n nums.txt
sort -rn nums.txt
```

`awk` adds into a variable and `END` prints at the end, `sort -n` sorts numerically, and `-r` reverses the order.  

Real output:  

```
sum= 60
10
20
30
30
20
10
```

What this proves: `sort` without `-n` sorts as text, and `10` comes before `9` in a text sort. `-n` is what makes it sort by value.  

## Something that makes a difference

Most people doing analysis spend an hour opening a file in an editor, and the line that does the same job is `grep`, `cut`, `sort` and `uniq -c`. Learn those four and you save more time than any other tool gives you.  
