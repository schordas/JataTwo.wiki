Welcome to the JataTwo wiki!

#Conventions
###File Names
File names are all lower case, words are separated by underscores. Example: example_file.coffee

###Variable Names
For JavaScript and CoffeeScript variable names are CamelCase. Example: exampleVariable.
For CSS variable names, words are separated by a dash. Example: example-variable.

#Practices
* DO NOT WORK ON MASTER BRANCH.
* Make sure you checkout the appropriate branch before coding.
* Make sure to add, commit, and pull before pushing code.
* Try to avoid working on the same piece of code at the same time as someone else to avoid merge conflicts. If you are going to work on the same file that someone else could be working on, remain in contact with them for the duration of your work to ensure you don't create merge conflicts.
* Don't merge a branch back into the branch it stems from without having at least one other person check for errors. 
* Make frequent, small commits. 
* Don't delete meteor packages if you can avoid it. Try to ensure the meteor package you intend to download is exactly what you need before downloading. 

##Useful Info
#Database
* run `meteor` in the meteor app
 * open new terminal window and run `meteor mongo`
* proceed database operation with `db.data.`
* To upload data use the following command

`mongoimport --db meteor --collection data --file <file_name>.csv --type csv --headerline -h localhost:3001`

#Useful Git Commands
Not that you need them, just thought I'd source them here.

* push a local branch to remote

`git push origin <local branch>`

* have local branch track remote branch

`git branch --set-upstream <local branch> origin/<remote branch>`

* delete local branch

`git branch -D <local branch>`

* delete remote branch

`git push origin :<remote branch (w/o origin/)>`

* update branch lists

`git branch -a or git branch -r`

then

`git remote update`
	
* if there are fewer remote branches than local branches

`git remote prune origin`

* checkout remote branch

`git checkout -b <local branch> origin/<remote branch>`


* checkout a local commit (revert changes)
reference: http://stackoverflow.com/questions/2007662/rollback-to-an-old-commit-using-git
* to checkout into the current branch

`git checkout <commit>`

* to checkout into a new branch

`git checkout <commit> -b <branchname>`




