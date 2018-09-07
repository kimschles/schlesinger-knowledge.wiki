## Nifty Things You Can Do in the Shell

* Create a file using `echo` and text redirection `>` 

`echo 'Hello World!' > say_hello.txt` 

* Append lines to a file using `echo` and text redirection `>>` 

`echo 'How are you?' >> say_hello.txt` 

* Use `cat` to look at the contents of one or more files 

`cat file1.txt file2.txt` 

* Look at the last part of one or more files with `tail` 

` tail file1.txt file2.txt` 

* Look at the last part of a file while it is being written 

`tail -f file1.txt`

* Count the number of words in one or more files with word count! 

`wc -w file1.txt` 

* Count the number of lines in one or more files
 
`wc -l file1.txt`

* Count the number of characters in one or more files 

`wc -m file1.txt` 

* Count the number of bytes in one or more files 

`wc -c file1.txt` 

* See all the information in one or more files 

`wc file1.txt`

* Look at your options (and add more!) for your shell  

`sudo nano /etc/shells`

* Change your default shell 

`chsh -s <path to your default shell>` 

* [Encode to base64](https://scottlinux.com/2012/09/01/encode-or-decode-base64-from-the-command-line/) 

`echo -n 'kim schlesinger was here' | base64` 
  * result: `a2ltIHNjaGxlc2luZ2VyIHdhcyBoZXJl` 

* Decode 

`echo -n 'a2ltIHNjaGxlc2luZ2VyIHdhcyBoZXJl' | base64 -D` 
  * result: `kim schlesinger was here` 
  * note: use `-d` for anything other than OSX  

* See the route tables on your machine

`netstat -rn`   

* SSH into an ubuntu server on port 2222 
`ssh -i <key> ubuntu@<address> -p 2222 -vvvv` 

* add read permissions to all users (owner/user, group, others)
`chmod a+r` 

* turn a group of commands into a single command that ssh can consume
`bash -c`

* Send _a lot_ of requests to a url
 `ab -n 30000 -c 100 http://<external_ip_here`
 * This sends 30,000 requests, 100 at a time

 * Add your rsa_id 
 `ssh-add` 

* Name server lookup
`nslookup <domain.com>`

*
`set +x` 

* Copy something from your cli to your mac clipboard 
`pbcopy` 
`echo $PWD | pbcopy` 


