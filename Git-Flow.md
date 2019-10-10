## here is description of git flow
### When implementing feature(resolving bug):
* create new branch with name "feature/TBFM-#" or "bugfix/TBFM-#"
`git branch -b feature/TBFM-[task number]`
* make changes7 add to commit and commit it
`git add [file_pates separated by space]`
`git commit -m "comment"`
`git push`
* create pull request on your branch
* wait for approve
* merge (with squash option) to master and delete dev branch