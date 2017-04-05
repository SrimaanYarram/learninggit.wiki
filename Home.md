# Learning Git & Git Tutorial

Getting Started

**Initializing a Repository in an Existing Directory**

`$ git init` : This creates a new subdirectory named .git that contains all of your necessary repository files – a Git repository skeleton.

```$ git add *.c`
$ git add LICENSE`
$ git commit -m 'initial project version'```

**Config** : The git config command can be used to change your Git configuration, including your username. 
To set your username for a specific repository, enter the following command in the root folder of your repository:

```Command-line
git config user.name "Srimaan Yarram" --> Set a new name 
git config user.name --> Verify the setting 
Srimaan Yarram 
```
**Checking the Status of Your Files**
`git status`



Undo a git add - remove files staged for a git commit
```
git reset filename.txt --> Will reset this specific file
git reset *.txt --> Will reset all the files which has extension as .txt
git reset --> Reset all the file which were added using `git add .`
```

git config --global user.name

git config --global user.name "Srimaan Yarram"


git config --global color.ui auto

http://nuclearsquid.com/writings/git-tricks-tips-workflows/


git log

Git Trouble shootings

Problem 1: Unable to push to a repo,
Error Message : Permission to Srimaan Yarram/coding exercises.git denied to geek fullstack.
Solution: Removed previous keychain entires for git, after that i was able to successfully push the code


Problem 2:
