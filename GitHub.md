How to clone a git repository?
* git - the stupid content tracker
* `git [--version] [--help] [-C <path>] [-c <name>=<value>] [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path] [-p|--paginate|-P|--no-pager] [--no-replace-objects] [--bare] [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>] [--super-prefix=<path>] <command> [<args>]`
* type `git clone <url from intra projectpage> <folder name>` in the terminal

How to add a new file into my local git repository?
* type `git add *` in the terminal to add files
* type `git add <filename>` in the terminal to a specific file only

How to show the actual git status? `git status`

How to commit a file to git?
* type `git commit -m "<comment>"` in the terminal

How to push the files into GitHub? 
* `git push`

How to show the git log?
* type `git log`
* -u show only files
* -s shows the short version

How to show the git branch?
* type `git branch`
* type `git branch -a` to see all branches

How to create an new branch?
* type `git branch <branch name>`
* type `git checkout -b <branch name>` to change to the new branch

How to change the selected branch?
* type `git checkout <branch name>`

How to delete an branch?
* type `git branch -d <branch name>`

How to delete outdated branches locally?
* `git remote prune origin`

How to read the ID from the git repository?
* type `git-get-tar-commit-id(1)`

How to get all files that have been pushed to git?
* go into the root directory of the cloned git repository and type `git ls-files`

How to restore a file from the git repository?
* type `git restore <filename>` in the correct location

How to set files to be ignored by git?
* `touch .gitinore`
* `echo <content to add> >> .gitignore`
* `git config --global core.excludefiles .gitignore`

How to show all the git commit comments?
* type `git log —pretty=%s`

How to connect via SSH to github?
* `git remote set-url origin git@github.com:username/<your-repository>.git`
* `git remote set-url --push origin ssh://git@github.com/<username>/<reponame>.git`
* `git remote set-url origin ssh://git@github.com/<username>/<reponame>.git`

How to force github to use the ssh connection instead of https?
* `git config --global url.ssh://git@github.com/.insteadOf https://github.com/`

How to move the git HEAD 3 commit’s back?
* `git reset --hard HEAD~3`

How to make the actual HEAD to the origin master?
* `git push --force`

How to discard changes made on a local machine for pulling git repository?
* `git reset –hard`
* `git clean -fxd`



