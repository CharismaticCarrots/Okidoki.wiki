### 1. Starting a new branch

- `git pull origin main` (is make sure main is up to date locally for you)
- `git checkout -b <<branch_name>>` (create your new branch to work on your component)

**Git branch Naming Conventions:**
`story#/short-issue-description/issue#`

**do work on slice**

### 2. Getting Ready to Merge

- `git add . `
- `git commit -m “message”`

#### Writing commit messages

`type (optional: scope) : summary in present tense #issueNumber`

**Examples of types:**

`feat`: (new feature for the user, not a new feature for build script)

`fix`: (bug fix for the user, not a fix to a build script)

`docs`: (changes to the documentation)

`style`: (formatting, missing semi colons, etc; no production code change)

`refactor`: (refactoring production code, eg. renaming a variable)

`test`: (adding missing tests, refactoring tests; no production code change)

`chore`: (updating grunt tasks etc; no production code change)


**Examples commit messages:**
`feat: improve performance with lazy load implementation for images`
`chore: update npm dependency to latest version`
`Fix bug preventing users from submitting the subscribe form`

**if you need to edit your commit message**

`git commit --amend -m "this commit message will replace the previous one"`
`git push origin BRANCH-NAME --force` - forcefully pushes this branch and replaces the remote version
### 3. Updating branch from main 
- `git checkout main` -- go back to the main branch 
- `git pull origin main` -- to make sure main is updated locally on your machine before merging
- `git checkout <<branch>>`
- `git merge main` : (merges main into your feature branch) – this is taking all the commits since you did made your branch and putting them at the end of your current branch, making sure you have all the new code from main in your branch

```
—-[ main ] — [ commit a ] — [ commit b ] 
	|______[ your branch ] — [ commit c ] — [ commit a ] — [ commit b ]
```
_above: example of what branches look like after merging with main_

This is now when you fix merge conflicts in VS code (they will be highlighted - you pick to keep your changes, or mains or a bit of both).

_if there are conflicts, then you will need to do the following after fixing them:_	
- `git add .`
- `git merge --continue` 

_if there are no conflicts, double check with `git status` and then proceed..._

### 4. Creating a pull request 

- `git push origin <<branch>>` 
- Open a pull request (in github) 
- Slack teammates that you created one!