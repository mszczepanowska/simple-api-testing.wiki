# Main commands used:
* `git status` - use always, after every step!
* `git diff` - use before adding file to stage
* `git log` - use when you commits history
* `git commit -m "some_message"` - to commit changes with message
* `git add .` - will add to stage all(.) changed files 
* `git add filename` - will add to stage only listed file
* `git commit --amend` - change last commit: 
  * if there is no changed files, then update last commit (e.g. change comment) - in commits history there will be only this commit, previous one will be overwritten
  * if there are staged files added by `git add` command, it will merge them to previous commit - in commits history there will be only one commit, previous one will be overwritten
* `git commit --amend --no-edit` - the same as above, but last commit message will be used