What is the 42 School mail address? - `<username>@student.42wolfsburg.de`

How to add the header to Vscode? `goto Workspace ⇒ extensions ⇒ 42 header`

How to add the 42 header into my .c file?
* `Windows - CTRL + ALT + H`
* `Mac - <btn> CMD + ALT + H`

How to check my code by norminette?
* `norminette [-h] [-d] [-o] [-v] [--cfile CFILE] [--hfile HFILE] [--filename FILENAME] [-R R] [file [file ...]]`
* type `norminette -R CheckForbiddenSourceHeader <filename>` in the terminal

How to set up my project for evaluation?
1. Goto the Intra page
2. Select the project
3. copy the repository link
4. clone it to an empty directory`git clone <git-link> <project folder>`
5. go into the directory `cd <project folder>`
6. look at all files `ls */*`
7. Back on Intra page - set project as finished green button
8. subscribe for a defense
9. select an available timeslot

How to set a time slot to evaluate another project?
1. on Intra page goto Evaluations - manage slots
2. select the time slot - be available
3. read the subject of the project before the evaluation
4. 15 min before the evaluation the name of the student is revealed
5. check the profile if the project has already been evaluated - if read the comments carefully

How to do the evaluation as evaluator?
1. clone the git repository `git clone <git-link> <project folder>` choose an empty folder or create a new one
2. go into the folder `cd <project folder>`
3. type `ls **/***` to check whether the files are there
4. If the folder is empty or something is missing - evaluate as **"Empty work"**
5. Type `norminette` to check (only in C project)
6. The evluated student should explain WHAT he has done and WHY he has done - if the student cant explain - evaluate as **"Cheat"**
7. open the first exercise folder and let the student explain every single line of code!
8. compile all the files type `gcc -Wall -Wextra -Werror <filename1> [filename2]` 
9. write a feedback and click on finish evaluation
