## here is description of git flow
### When implementing feature(resolving bug):
* create new branch with name "feature/TBFM-#" or "bugfix/TBFM-#"<br>
`git branch -b feature/TBFM-[task number]`
* make changes7 add to commit and commit it<br>
`git add [file_pates separated by space]`<br>
`git commit -m "comment"`<br>
`git push`
* create pull request on your branch<br>
* wait for approve
* merge (with squash option) to master and delete dev branch