# Learning Git & Git Tutorial

Getting Started

**Initializing a Repository in an Existing Directory**

`$ git init` : This creates a new subdirectory named .git that contains all of your necessary repository files – a Git repository skeleton.

`$ git add *.c`
`$ git add LICENSE`
`$ git commit -m 'initial project version'`

The git config command can be used to change your Git configuration, including your username. 

To set your username for a specific repository, enter the following command in the root folder of your repository:

```Command-line
```command git config user.name "Srimaan Yarram" ```
```command # Set a new name ```
```command git config user.name ```
```command # Verify the setting ```
```command Srimaan Yarram ```
```

git config user.name "Srimaan Yarram"

git config --global user.name

git config --global user.name "Srimaan Yarram"







Git Trouble shootings

Problem 1: Unable to push to a repo,
Error Message : Permission to Srimaan Yarram/coding exercises.git denied to geek fullstack.
Solution: Removed previous keychain entires for git, after that i was able to successfully push the code


Problem 2:
