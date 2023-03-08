How to clear the terminal screen?<br>
`CTRL + L` will move the terminal down<br>
`clear` will clear it really.

How to execute a file in the terminal? `./<filename>` `bash ~/../../ <filename>`

How to install a .deb file? `sudo apt install ./<filename>.deb`

How to fix broken installations? `sudo apt update && sudo apt upgrade && sudo apt --fix-broken install`

How to read the manual in shell? `man <parameter>`

How to search in the manual? '/<searchword>` press N (forwards) and Shift + N (backwards) 

How to get the path of the current filesystem? `pwd` `echo ~`

How to see all the files in the current directory? `ls` `ls */*` includes subfolders

How to create a new folder/directory? `mkdir <foldername> <foldername2> ... <foldernameN>`

How to change the folder/directory
* type `cd <foldername>` to go down ⤵️ `cd <foldername>/<foldername>...`
* type `cd ..` to go up ⤴️
* type `cd` to go fast to the root directory
* pressing TAB will auto-complete the file/folder name

How to change the root user password?
* sudo passwd root

How to change to the root user?
* su -

How to deletea whole folder with all content in it?
* `rmdir [−p] <dir...>`
* `rm -rf <foldername>`

How to understand the access rights shown with `ls -l` ?
* first 3 letters for the user rightsrwx ⇒ read, write, execute
* second 3 letters for the staff rights r-x ⇒ read, -no write, execute
* third is for all other user rights --x ⇒ -no read, -no write, execute
* can also interpreted as rwx ⇒ 421

How to change access rights?
* chmod — change the file modes
* chmod [−R] mode <file>
* type `chmod <who><add/take away><rights>`
  * <who> u ⇒ user, g ⇒ group, o ⇒ other , a ⇒ all
  * `<add> ⇒ + ,<take away> ⇒ -`
  * `<rights> r/x/w` in the terminal
* chmod u=rwx,g=rwx,o=rwx <file_name> change all with on command
  * r = 4 + w = 2 + x = 1 = 7 = rwx
  * r = 4 + w = 2 + x = 0 = 6 = rw-
  * r = 4 + w = 0 + x = 0 = 4 = r—
  * r = 0 + w = 2 + x = 0 = 2 = -w-
  * r = 0 + w = 0 + x = 1 = 1 = —x 

How to find/show files and folders/directories?
* find — find files
* `find [−H|−L] path... [operand_expression...]`
* type `find .` to see all files and directories 🌴
* type `find . -name <searchfile>` to search for a specific file
* type `find . -type d` to search for all directories
* type `find . -maxdepth <number of depth>` to search only to the maxdepth

How to read the contend of a file? `cat <filename>`

How to get information a file content?
* wc — word, line, and byte or character count
* `wc [−c|−m] [−lw] [file...]`
* type `wc *.txt` in the terminal
* type `echo *.txt` in the terminal
* type `wc -l <filename>` to count the number of lines
* type `wc -w <filename>` to count the number of words
* type `wc -c <filename>` to count the number of characters

How to read the contend of a file partly?
* head — copy the first part of files
  * `head [−n number] [file...]`
  * type `head -n <number of lines> <filename>` in the terminal
  * type `head -c <number of chars> <filename>`
* tail — copy the last part of a file
  * `tail [−f] [−c number|−n number] [file]`
  * type `tail -n <number of lines> <filename>`
  * type `tail -c <number of chars> <filename>`

How to look up in a file and echo the line?
* grep — search a file for a pattern
* `grep [−E|−F] [−c|−l|−q] [−insvx] −e pattern_list [−e pattern_list]... [−f pattern_file]... [file...]`
* type `grep <searchword> <filename>` in the terminal to show all lines that include `<searchword>`
* type `grep -v <serachword> <filename>` to show all lines that not include `<searchword> -i` turns searchword into case insensitiv one
* `grep -m5 "commit"` will only show 5 lines with the chars "commit " in it

How to read the full contend of a file?
* type more <filename> in the terminal
* to look up inside the file use /<*> it is case sensitiv

How to change the date last modified of a file?
* touch — change file access and modification times
* `touch [−acm] [−r ref_file|−t time|−d date_time] <filename>`
* type `touch -t YYYYMMDD <filename>` in the terminal

How to create a new file?
* type `touch <filename> <filename2> ... <filenameN>` in the terminal it is possible to create multiple files at once
* with `touch <filename>{1..n}` you can create multiple files at once

How to change the timestamp of a symbolic link? type touch -h -t <CCYYMMDDhhmm> <filename> in the terminal``

How to create a variable in the shell? `type <varname> =<content> in the terminal`

How to read the contents of a variable? `show`

How to create a subshell? `type sh in the terminal`

How to leave a sub- shell? `type exit in the terminal`

How to show the environment variables?
* env — set the environment for command invocation
* `env [−i] [name=value]... [utility [argument...]]`
* type `env` in the terminal to see all variables

How to make a variable available in a subshell? `type export <varname> in the terminal`

How to use a placeholder in the terminal?
* type `?` for a single character ⇒ `t???.*` will show every file beginning with letter 't' and maximum of 4 letters
* `*` for everything ⇒ `t*.*` will show every txt file beginning with a 't' in the current folder

How to link files? Create a symbolic link?
* ln — link files
* `ln [−fs] [−L|−P] <source_file> <target_file>`
* type `ln -fs <source_file> <target_file>`
  * −f Force existing destination pathnames to be removed to allow the link.
  * −s Create symbolic links instead of hard links. If the −s option is specified, the −L and −P options shall be silently ignored.

How to move a file?
* mv — move files
* `mv [−if] <source_file> <target_file>`
* type `mv <filename> <path>` in the terminal

How to copy a file?
* cp — copy files
* `cp −R [−H|−L|−P] [−fip] source_file... target`
* type `cp -r <source> <target>` ⇒ `cp -r ~/projects/shell_00 ~/projects/shell_00v2`

How to copy files and subdirectories?
* type `cp -r <source>** <target>`
* type `cp -r ~/projects/c_01_check/** ~/projects/c_01_v2/` in the terminal

How to copy a file from an external resource?
* Wget - The non-interactive network downloader.
* `wget [option]... [URL]...`
* in the current folder type `wget <ATTACHMENT URL> <filename>`

How to compare to files?
* patch - apply a diff file to an original
* `patch [options] [originalfile [patchfile]]`

How to unzip a .tar.gz file? `tar -xvzf <filename>.tar.gz`
* Examples:
* `tar -cf archive.tar foo bar` Create archive.tar from files foo and bar.
* `tar -tvf archive.tar` List all files in archive.tar verbosely.
* `tar -xf archive.tar` Extract all files from archive.tar.
* Main operation mode:
  * -c, --create  create a new archive
  * -t, --list  list the contents of an archive
  * -x, --extract, --get  extract files from an archive
  * -f, --file=ARCHIVE  use archive file or device ARCHIVE
  * -v, --verbose  verbosely list files processed

How to edit an output stream?
* sed — stream editor
* `sed [−n] script [file...]`
* `sed [−n] −e script [−e script]... [−f script_file]... [file...]`
* `sed [−n] [−e script]... −f script_file [−f script_file]... [file...]`
* script → `"s/.sh//"`
  * `s/` → [2addr]s/BRE/replacement/flags
  * `.sh` → shall be replaced
  * `//` → by nothing

How to cut selected fields of a line in a file?
* cut — cut out selected fields of each line of a file
* `cut −b list [−n] [file...]`
* `cut −c list [file...]`
* `cut −f list [−d delim] [−s] [file...]`
* `cut -b 8-` binary cut at the beginning of byte 8 open end

How to echo a char or a string?
* `echo '*'`
* `echo "*"`
* `echo \*`

How to open a calculator in the Shell?
* type `bc` in the terminal
* type for example `6*7` ⇒ 42
* x=6 '\n' y=7'\n' x*y ⇒ 42
* to leave type `quit`

How to end a process that is waiting for input?
* `CTRL + D`
* `CTRL + C`
* `CTRL + \`

What are the default streams? 
* 0 - stdin - standard input
* 1 - stdout - standard output
* 2 - stderr - standard error

How to redirect the output of a function to another one as input? `|` pipe
* type `<function1> | <function2>` to redirect

How to redirect the output of a function to a file? `>` redirect out
* type `<function> > <filename>` in the terminal to overwrite an existing file
* type `<function> >> <filename>` in the terminal to concatenate an existing file

How to redirect the error output to a file? `2>` redirect stderr out
* type `<function> 2> <filename>` in the terminal

How to redirect stdout and stderr in one file?
* type `<function> [arg] > <filename> 2>&1`

How to input a file to a function? `<` redirect in
* type `<function> [arg] < <filename>` in the terminal

How to write directly into a file? `>` `>>`
* type `echo <content to add> >> <filename>` to concatenate
* type `echo <content to add> > <filename>` to overwrite existing file

How to send multiple texts to a function? `<<` heredoc
* type `<function> << <text to stop the input>`

How to return the user id?
* id — return user identity
* `id −u [−nr] [user]`

What does "POSIX" mean?
* POSIX Portable Operating System Interface

What is a magic file?
* file — determine file type
* `file [-bcdEhiklLNnprsSvzZ0] [--apple] [--extension] [--mime-encoding] [--mime-type] [-e testname] [-F separator] [-f namefile] [-m magicfiles] [-P name=value] file ...`
* `file -C [-m magicfiles]`
* `file [--help]`
* magic — file command's magic pattern file
* `<offset> <type> <test> <message>`
* The most important thing to remember is that each line in the file specifies a test. Each test is made up of 4 items, which are separated by one or more whitespace characters (usually tabs, but spaces appear to work as well):
offset – specifies the offset, in bytes, into the file of the data which is to be tested.
type – the type of the data to be tested (see here for a list of all possible values) .
test – the value to be compared with the value from the file.
message – the message to be printed if the comparison succeeds
* `file -C -m <your magic file>`
* `file -m <your magic file>`

How to check occupied space on disk?
* `du -sh *`
* 
* fdisk -l
* lsblk

How to create my own Makefile?
* `touch Makefile` to create the file
* then add all the necessary lines from the tutorial
  * https://noahloomans.com/tutorials/makefile/
  * https://makefiletutorial.com/

How to install Valgrind on Linux?
* type `apt install valgrind`

How to check actual Valgrind version?
* type `valgrind --version`

How to check for memory leaks?
* use `valgrind --leak-check=full <executeble file>`

How to create my own library?
* ar - create, modify, and extract from archives
* `ar [-X32_64] [-]p[mod] [--plugin name] [--target bfdname] [--output dirname] [relpos] [count] archive [member...]`
* `r` Insert the files member... into archive (with replacement).
* `c` Create the archive.
* You need the compiled *.o files
* 'ar rc <library name>.a <inputfile0>.o ...<inputfilen>.o`
* `ranlib libstr.a` creates an index in the library

How to use my own library?
* Use the `-L<path> -l<libraryname>`
* `libstr.a`
* `gcc -Wall -Wextra -Werror <filename1> -L. -lstr`
* `-I <dir>` Add directory to include search path
* `-L <dir>` Add directory to library search path

How search for all files of a specific type?
* `find . -type f 2>/dev/null | grep -e .pdf$`

How to list USB devices?
* `lsusb`

How to show mounted drives?
* `fdisk -l`

How to create a SSH Key?
* `ssh-keygen -t rsa`
* `<folder>/.ssh/ih_rsa.pub`

How to mount drives?
* `sudo mount -v -t ext4 /dev/sdb3 $LFS`
* `sudo mount -v -t vfat /dev/sdb1 $LFS/boot`
* `sudo /sbin/swapon -v /dev/sdb2`

How to check the swap partion?
* `cat /proc/swaps`

How to check partions and disks?
* `fdisk -l`
* `df -h`
* `lsblk`

How to show files/folders in treeview?
* use [tree](https://www.cyberciti.biz/faq/linux-show-directory-structure-command-line/)
* `sudo apt-get install tree`
* `tree --help` || `man tree`

How to open a new terminal?
* shortcut `ALT + CTRL + T`

Hot to open a new terminal from the current path in a new window?
* shortcut `CTRL + SHIFT + N`

How to open a new tab inside a terminal?
* shortcut `CTRL + SHIFT + T`