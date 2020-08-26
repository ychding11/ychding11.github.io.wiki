## git
### config
- git check configure info:  `git config --local --list`
- git modify configure info: `git config --local -e`
### rebase
- git rebase is useful, it creates new commit based on user's pick. `git rebase -i commit-id`
### branch
- git list all branches, local and remote:  `git branch -a`  `git branch -avv`
- git list all local branches: `git branch --list`
- git branch rename `git branch -m new-branch-name` 
- git **create** a branch and **check out**  something to the newly created branch
  -  `git checkout -b branch_name`
  -  `git checkout -b branch_name tag-name`
  -  `git checkout -b branch_name commit-id`
  -  `git checkout -b branch_name remote-branch-name`
### log
- grep git commit message from all branches `git log --all --grep="1.4.203"`
- `git log -p -1` , show git diff of latest commit. [link](https://www.git-tower.com/learn/git/ebook/en/command-line/advanced-topics/diffs)
- `git diff --staged` , only show staged difference
- see more advanced examples for git log. [linke](https://www.atlassian.com/git/tutorials/git-log)
### tag
- git **create** a branch and **check out** to this newly created branch from a certain tag `git checkout -b test 3.4.0`
- show all available tags in repo `git tag -l`
- show a specific tag's time `git log -1 --format=%ai 3.4.0`
### status at both local and remote
- git **update remote refs** to check local repo status: `git remote -v update` `git status`
- git check the common ancestor of two branches: `git merge-base develop origin/develop`  `git merge-base @ @{u}`
- git remove **tracked and untracked** modification: `git stash -u`, --include-untracked
- git check local tracked upstream branch: `git rev-parse --abbrev-ref --symbolic-full-name @{u}`
### git bash for Mac
- a good utility for git on Mac OS. [git-bash-for-mac](https://github.com/fabriziocucci/git-bash-for-mac) 

## graphviz
- [gravizo](http://www.gravizo.com/)
- [graphviz](https://www.graphviz.org/)
- [graphviz@youtube](https://www.youtube.com/watch?v=JXfobuvyFOA)
- [using-graphviz-drawing](http://icodeit.org/2015/11/using-graphviz-drawing/)

## xcode
-  list info about xcode project
  - `xcodebuild -list -project MyProject.xcodeproj`
- build a certain scheme in xcode project
  - ` xcodebuild -scheme <your_scheme_name> build`
- more reference
  - [command line with xcode](https://developer.apple.com/library/archive/technotes/tn2339/_index.html)
### shortcuts
- go to head and tail in mac bash
  - `ctrl+A`, `ctrl+E`
- go back to dock
  - `ctrl+F3`
- build a single source file.
  - 'CTRL + COMMAND + B`
- check git commit history
  - `shift+command+alt+Enter`, go to version editor
  - `command+enter`, go back to standard editor
### Clang
- Clang is intended to work atop LLVM.
- Clang is easy to embed into other applications.
- Clang also maintains ABI compatibility with GCC-generated object code. 
- Clang is designed to be highly compatible with GCC.
- Clang only compiles C-like languages, such as C, C++, Objective-C, Objective-C++, OpenCL, and CUDA.
- Clang retains more information during the compiling process than GCC to preserve the overall form of the original code.
  - IDEs can index the output of the compiler during compiling
  - compiler can offer source code indexing, syntax checking, and other features
- [Clang](https://en.wikipedia.org/wiki/Clang)
### Objective-C
- In Objective-C one does not call a method; one sends a message.
  - message-passing system has no type checking. 
  - the receiver is not guaranteed to respond to a message.
  - In a Simula-style language, the method name is in most cases bound to a section of code  by the compiler. 
  - In Smalltalk and Objective-C, the target of a message is resolved at runtime, receiving object interpreting message.
- Objective-C derives its object syntax from Smalltalk
  - the syntax for object-oriented features is an implementation of Smalltalk-style messaging
- Objective-C is a thin layer atop C, and is a "strict superset" of C.
  - compile any C program with an Objective-C compiler
  - freely include C language code within an Objective-C class