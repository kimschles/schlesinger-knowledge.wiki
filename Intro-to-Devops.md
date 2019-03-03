# SoFree Intro to DevOps Course

https://gitlab.com/asayre/introtodevops

---- 
Class Norms 

_TO DO_ 


--- 

## 0. Bash Warmup (Kim)
_By the end of this lab, you will:_ 
1. Create a directory with `mkdir` 
1. Change into a directory with `cd` 
1. Create a file with `touch` 
or if you already know these commands, learn three new commands from this [Command Line CheatSheet](https://www.shortcutfoo.com/app/dojos/command-line/cheatsheet)

### Instructions: 
* Create a directory called `newDir`
* Change into the directory `newDir`
* Create a file called `newFile.md` 

### Resources 
* [Command Line CheatSheet](https://www.shortcutfoo.com/app/dojos/command-line/cheatsheet)
* [Terminus- a command line game!](http://web.mit.edu/mprat/Public/web/Terminus/Web/main.html)


## 1. GitLab (Kim)
_By the end of this lab, you will:_
1. Setup SSH keys 
1. Create and clone a new gitlab repo
1. Commit and push to your new gitlab repo
1. Clone an existing gitlab repo

* [ ] PR to generate token and create repo from the gitlab gui 
* [ ] PR to tidy up this lab. May have too many steps. 

## 2. Docker (Anthony)
* Containers are like VMS, but not 
* Kind of like application binaries, but not quite 

## 3. Basic Webserver (Anthony)
* Native Linux open command: `xdg open <file_path>`

## 4. Cloud Infrastructure 1 (Silva)
## 5. Cloud Infrastructure 2 (Silva)

## 6. Continuous Integration (Kim)
_By the end of this lab, you will:_
1. Configure a gitlab pipeline to build and test the webserver
1. Configure a gitlab pipeline to push the latest image to the container registry
1. Define Continuous Integration  
1. Explain what 'pipeline,' 'stage, 'jobs' and 'scripts' mean in the context of Continuous Integration

* _Make sure to draw a diagram for this lab_ 
* `dind` is docker in docker. This image ensures that the docker daemon is available to us. 


## 7. Manual Deployment (Kim)
_By the end of this lab, you will:_
1. Authenticate the server to the gitlab container registry
1. Add authentication in the CloudFormation template
1. Run the webserver on your EC2 instance 
1. Confirm your webserver is running on the internet

## 8. Automated Deployment (All)
_By the end of this lab, you will:_
1. Automate the steps to deploy your webserver using a bash script
1. Configure the GitLab pipeline to deploy the webserver using the bash script 

## 9. Everything All At Once (All)
_By the end of this lab, you will:_
1. Change your webserver, commit your change and track the change through the CI pipeline