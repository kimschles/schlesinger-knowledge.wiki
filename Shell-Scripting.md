First line: `#!/bin/bash`
Run file by adding `./` at the beginning 
* For example: `./say_hello.sh`


## Change a file to be executable 
1. Look at the file:
    * `ls -l <filename.sh>`
1. If this is at the beginning of the file (`-rw-r--r--`), you need to change it to be executable 
1. Change the file permissions:
    * `chmod 755 <filename.sh>`
> [The shorthand 755 is often used for scripts as it allows you the owner to write or modify the script and for everyone to execute the script.](https://ryanstutorials.net/bash-scripting-tutorial/bash-script.php)
1. A _different_ way to make a file executatble 
    * `chmod +x <filename.sh>` 

A cron job is when you schedule a recurring task (when a script is run)

the `$PATH` variable is a set of folders where executable programs live.

## Isolate the name of the directory you're in
`DIRECTORY_NAME= pwd | xargs basename` 
`echo $DIRECTORY_NAME`

`${PWD##*/}` 