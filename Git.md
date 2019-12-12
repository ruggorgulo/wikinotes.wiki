### Table of content

* Documentation
   * [Documentation Links](#documentation-links)
   * [Articles](#articles)
   * [Books](#books)
* [Configuration](#configuration)
* Tricks
   * [SSH keypair authentication](#ssh-keypair-authentication)
   * [Stored password on windows](#stored-password-on-windows)
   * [Fetch from "common" repo, push to "private" repo](#fetch-from-common-repo-push-to-private-repo)
* Cheat sheet
   * Clone
   * Make changes
   * Review history
   * Refactor file names
   * Suppress tracking
   * Branching and merging
   * Stash
   * Synchronize GitHub



# Documentation

### Documentation Links
* https://git-scm.com/docs
* https://help.github.com/
* https://githowto.com/

### Articles

* Connecting to GitHub with SSH https://help.github.com/en/articles/connecting-to-github-with-ssh
   * [Checking for existing SSH keys](https://help.github.com/en/articles/checking-for-existing-ssh-keys)
   * [Generating a new SSH key and adding it to the ssh-agent](https://help.github.com/en/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
   * [Working with SSH key passphrases](https://help.github.com/en/articles/working-with-ssh-key-passphrases)
* Git Stash Tutorial  https://www.atlassian.com/git/tutorials/saving-changes/git-stash
 

###  Books

The **Pro Git** book, by Scott Chacon and Ben Straub. Released under the Creative Commons Attribution Non Commercial Share Alike 3.0 license.
Online + pdf + epub + mobi:<br>
https://git-scm.com/book/en/v2

The **Git Magic** book by Ben Lynn. Released under the GNU General Public License version 3
Online + pdf + epub:<br>
http://www-cs-students.stanford.edu/~blynn/gitmagic/index.html

Free PDF + EPUB reader for windows (portable app):<br>
https://portableapps.com/apps/office/sumatra_pdf_portable

# Configuration

#### set Meld as git mergetool and git difftool (linux)
```
git config --global merge.tool meld
git config --global diff.tool meld
```

additionally on Windows
```
git config --global mergetool.meld.path "C:/Programs/MeldPortable/App/Meld/Meld.exe"
git config --global difftool.meld.path "C:/Programs/MeldPortable/App/Meld/Meld.exe"
```

See also
* https://git-scm.com/docs/git-mergetool
* https://git-scm.com/docs/git-difftool
* Portable Apps https://portableapps.com/apps
* Meld Portable https://sourceforge.net/projects/mwayne/files/MeldPortable/


# Tricks

### SSH keypair authentication
On Linux Mint Mate 19:
* Generate key pair `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"` (substituting in your GitHub email address)
* Add your SSH __private__ key to the ssh-agent `ssh-add ~/.ssh/id_rsa`
* Add the __public__ key to GitHub: Settings → SSH and GPG keys → New SSH key. Paste the key content here

See also: Connecting to GitHub with SSH https://help.github.com/en/articles/connecting-to-github-with-ssh

### Stored password on windows
Open Control panel (the classic one, not Windows 10 settings). Go to User Acounts → Credential Manager → Windows Credentials. Find the guilty one, remove it.

### Fetch from "common" repo, push to "private" repo
1. clone the "fetching" repo
2. `git remote -v` print all remotes
3. `git remote set-url --push origin another_repo` change the remote repo just for the pushes
4. `git remote -v` print all remotes

### Remove last commit from remote git repository
Be careful that this will create an "alternate reality" for people who have already fetch/pulled/cloned from the remote repository.
1. remove commit locally:  `git reset HEAD^`
2. force-push the new HEAD commit: `git push origin +HEAD`

If you want to still have it in your local repository and only remove it from the remote, then you can use:<br/>
`git push origin +HEAD^:<name of your branch, most likely 'master'>`

### Diff single commit

Use `git show 15dc8` It'll show you the log message for the commit, and the diff of that particular commit.
If you want only diff, you can use `git diff-tree -p 15dc8`

Use: git diff 15dc8^! _The r1^@ notation means all parents of r1. r1^! includes commit r1 but excludes all of its parents._ This means that you can use 15dc8^! as a shorthand for 15dc8^..15dc8 anywhere in git where revisions are needed. For diff command the git diff 15dc8^..15dc8 is understood as git diff 15dc8^ 15dc8, which means the difference between parent of commit (15dc8^) and commit (15dc8).

### Git log to get commits only for a specific branch

I want to list all commits that are only part of a specific branch.

With the following, it lists all the commits from the branch, but also from the parent (master)
```
git log mybranch
```

The other option I found, was to exclude the commits reachable by master and gives me what I want, BUT I would like to avoid the need of knowing the other branches names.
```
git log mybranch --not master
```

Ignore merger from master
```
git log --oneline --no-merges master..
```


# Git Cheat Sheet

## Clone

#### Behind proxy
```
export HTTPS_PROXY=user:password@proxy.example.com:8080
git clone 'https://githttps://github.com/ruggorgulo/wikinotes.git'
git config http.proxy http://user:password@proxy.example.com:8080
```
Don't worry about https. As long as the specified proxy server supports http, and https, then one entry in the config file will suffice.

#### Configure
```
git config user.name "Mona Lisa"
git config user.email "email@example.com"
```

## Make changes
Review edits and craft a commit transaction
* `git status` list all new or modified files to be committed 
* `git diff` show file differences not yet staged 
* `git add [file]` snapshot the file in preparation for versioning 
* `git diff --staged` show file differences between staging and the last file version 
* `git reset [file]` unstage the file, but preserve its contents
* `git commit -m '[descriptive message]'` record file snapshots permanently in version history 

## Review history
Browse and inspect the evolution of project files
* `git log` list version history for the current branch 
* `git log --follow [file]` list version history for the file, including renames
* `git diff [first-branch]...[second-branch]` show content differences between two branches
* `git show [commit]` output metadata and content changes of the specified commit


## Refactor file names
Relocate and remove versioned files
* `git rm [file]` delete the file from the working directory and stages the deletion
* `git rm --cached [file]` remove the file from version control but preserves the file locally 
* `git mv [file-original] [file-renamed]` Change the file name and prepare it for commit

## Suppress tracking
Exclude temporary files and paths
* ```
   *.log
   build/
   temp-*
   ```
   A text file named .gitignore suppresses accidental versioning of files and paths matching the specified patterns
* `git ls-files --others --ignored --exclude-standard` list all ignored files in this project 


## Branching and merging
Name a series of commits and combine completed efforts
* `git branch` list all local branches in the current repository
* `git checkout [branch-name]` switch to the specified branch (local or remote) and update working directory 
* `git merge [branch-name]` combine the specified branch’s history into the current branch
* `git mergetool` resolve merge conflicts using your configured merge tool (e.g. Meld)
* `git branch [branch-name]` create a new branch
* `git branch -d [branch-name]` delete the specified branch 

## Stash
Shelve and restore incomplete changes
* `git stash` temporarily store all modified tracked files 
* `git stash pop` restore the most recently stashed files
* `git stash list` list all stashed changesets
*`git stash drop`  discard the most recently stashed changeset

## Synchronize GitHub
Register a remote (URL) and exchange repository history
* `git clone [url]` get remote repository to local computer
* `git fetch [remote]` download all history from the remote repository
* `git merge [remote]/[branch]` combine the remote branch into the current local branch
* `git push [remote] [branch]` upload all local branch commits to GitHub
* `git pull` download bookmark history and incorporates changes


## Http Proxy - the complicated way

1. create local directory:
   ```
   mkdir wikinotes-ruggorgulo
   cd wikinotes-ruggorgulo
   ```
1. create local repository:
   ```
   git init
   ```
1. add remote:
   ```
   git remote add origin https://github.com/ruggorgulo/wikinotes.git
   ```
1. set proxy just for this repo:
   ```
   git config http.proxy http://myusername:mypassword@myproxyserver:8080
   ```
   Don't worry about https. As long as the specified proxy server supports http, and https, then one entry in the config file will suffice.
1. pull for the first time:
   ```
   git pull origin master
   ```
1. set tracking information:
   ```
   git branch --set-upstream-to=origin/master master
   ```

Now it is possible to do just `git pull` or `git push` without any extra parameters.