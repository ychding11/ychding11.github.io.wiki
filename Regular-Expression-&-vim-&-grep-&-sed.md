## sed
### questions
1. How to instruct `sed` only output matched patterns not matched lines ?

### example usage
-  `sed -n '11,118{/gv100_qmd_3_/{=;p}}' filepath`
   > - `=` print line number of matched lines.
   > - `p` print matched lines.
   > - `-n` By default, sed prints out the pattern space at the end of each cycle through the script (see How sed works). These options disable this automatic printing, and sed only produces output when explicitly told to via the `p` command.

### Reference
- [sed manual](https://www.gnu.org/software/sed/manual/sed.html)

## Vim
- vim **not** match: 
  > - `:v/pattern/p` 
- regexp error: 
  > - `warp:0x[0-9]\+*SETLMEMBASE`    
  >   - E871: (NFA regexp) Can't have a multi follow a multi !
- `:edit`, reload opened file after external application changes it.
- calculate matched item number.
  > `:%s///n`
- close split window, only keep current one.
  > `:only` 
- close all split windows.
  > `:qa` 
- execute shell command in vim.
  > `:!command`
- automatically insert space characters whenever the tab key is pressed.
  > `:set expandtab`
- control space number. **all the new tab characters entered will be changed to spaces.But not affect the existing tab characters.**
  > `:set tabstop=4`
- save regular expression search result into external file.
  > `:g/href="\v([a-z_/]+)"/.w >> outfile`
    - `.w` only save matched lines to outfile, requiring outfile exist.
    - `.w!` create outfile if it does not exist.

### other Example
- shell command to construct a string like function **prinf()** in c stdlib. 
  > **printf 'Welcome %d\n' `seq 1 4`**
    - `` is used to reference command result in **_tcsh_**. 
    - This command is much like a single line for loop.
    - _**How does tcsh interpret this command?**_
- commands to list duplicate lines and their occurrences.
  > `cat temp.txt | sort | uniq -c`
- clear a file contents in tcsh.
  > `:>filename`

### character range

[123] and [321] define the same character range.
Examples:

| [0-9a-zA-Z] | letters and digits                                                                                              |
|-------------|-----------------------------------------------------------------------------------------------------------------|
| [^A-Z]      | not want to matched character.   "^" will lose its special meaning if it's not the first character in the range |
| "[^"]\+"    | match quoted text                                                                                               |
| \\.\s\+[a-z] | match new sentence does not start with a capital letter. \. escape the special meaning of .                     |

### vim regular expression quantifier and metacharacters

These quantifiers are trying to match as much as possible texts.

| Greedy Quantifier | Description                                                                                                        |
|-------------------|--------------------------------------------------------------------------------------------------------------------|
| *                 | matches 0 or more of the preceding characters, ranges or metacharacters .* matches everything including empty line |
| \+                | matches 1 or more of the preceding characters...                                                                   |
| \=                | matches 0 or 1 more of the preceding characters...                                                                 |
| \{n,m}            | matches from n to m of the preceding characters...                                                                 |
| \{n}              | matches exactly n times of the preceding characters...                                                             |
| \{,m}             | matches at most m (from 0 to m) of the preceding characters...                                                     |
| \{n,}             | matches at least n of of the preceding characters...                                                               |
| NOTE              | n > 0 && m > 0                                                                                                     |

Non-greedy quantifiers can be very useful sometimes.

| Non-greedy Quantifier | Description                                                 |
|-----------------------|-------------------------------------------------------------|
| \{-}                  | matches 0 or more of the preceding atom, as few as possible |
| \{-n,m}               | matches 1 or more of the preceding characters...            |
| \{-n,}                | matches at lease or more of the preceding characters...     |
| \{-,m}                | matches 1 or more of the preceding characters...            |
| NOTE                  | where n and m are positive integers (>0)                    |

Metacharacters coming with quantifiers give magic power in regular expression match.

| #  | Matching                                           | #  | Matching                      |
|----|----------------------------------------------------|----|-------------------------------|
| .  | any character except new line                      |    |                               |
| \s | whitespace character                               | \S | non-whitespace character      |
| \d | digit                                              | \D | non-digit                     |
| \x | hex digit                                          | \X | non-hex digit                 |
| \o | octal digit                                        | \O | non-octal digit               |
| \h | head of word character (a,b,c...z,A,B,C...Z and _) | \H | non-head of word character    |
| \p | printable character                                | \P | like \p, but excluding digits |
| \w | word character                                     | \W | non-word character            |

### group and backreference
We can group parts of the pattern expression enclosing them with **"\("** and **"\)"** and refer to them inside the *replacement pattern* by their special number **\1, \2 ... \9**. Typical example is as following.

> 1. swapping first two words of the line, `s:\(\w\+\)\(\s\+\)\(\w\+\):\3\2\1:`. In this example, it defines 3 pattern group: `\(\w\+\),\(\s\+\),\(\w\+\)`.
> 2. add "()" to web link, `%s/\( http.*\)/(\1)/g`. In this example, it only defines 1 pattern group：`\( http.*\)`。 

### reference
- [vimregex](http://vimregex.com/). It is very usefull.
- [vim regular expression](http://www.cnblogs.com/PegasusWang/p/3153300.html)
- [vim doc](http://vimdoc.sourceforge.net/htmldoc/pattern.html)
- [vim converting tabs to spaces](http://vim.wikia.com/wiki/Converting_tabs_to_spaces)

## grep
### Questions
1. Does `grep` support *range search* specified by line number like `sed` ?

### grep Example
- grep's regular expression has no meta character **'\s'**.
- suppress file path on output.
  > `grep -h`
- only output matched.
  > `grep -o`

### quantifier

- ^ (Caret)            match expression at the start of a line, as in ^A.
- $ (Question)         match expression at the end of a line, as in A$.
- \ (Back Slash)       turn off the special meaning of the next character, as in \^.
- [] (Brackets)       match any one of the enclosed characters, as in [aeiou].Use Hyphen "-" for a range, as in [0-9].
- [^ ]                 match any one character except those enclosed in [ ], as in [^0-9].
- . (Period)           match a single character of any value, except end of line.
- \* (Asterisk)         match zero or more of the preceding character or expression.
- \{x,y\}              match x to y occurrences of the preceding.
- \{x\}                match exactly x occurrences of the preceding.
- \{x,\}               match x or more occurrences of the preceding.


- [regexpr](http://www.robelle.com/smugbook/regexpr.html)
