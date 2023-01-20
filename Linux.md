How to clear the terminal screen? `CTRL + L`

How to execute a file in the terminal? `./<filename>` `bash ~/../../ <filename>`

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
