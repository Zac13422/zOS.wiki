

zOS is an operating system designed for Computercraft's computers. It's designed for normal and advanced computers  but not for their pocket counterparts.

> Summary :  
> [[1. Installation | Getting-started#1-installation]]  
> [[1.1 Install process | Getting-started#11-install-process]]  
> [[2. Usage | Getting-started#2-usage]]  
> [[2.1 The Interface | Getting-started#21-the-interface]]  
> [[2.2 The Directories | Getting-started#22-the-directories]]  
> [[2.3 The programs | Getting-started#23-the-programs]]  
> [[3. Versions | Getting-started#3-versions]]  


# 1. Installation 

To install zOS you need to run on your computer the following command :  
> pastebin run 4KUJMN3g  

The installer's source code can be viewed here : <http://pastebin.com/4KUJMN3g>

## 1.1 Install process  

As of 0.2 the installer does the following things :  
1st Part:  
-Ask you if you want to use the testing branch.  
-Warning you that zOS format the entire hard drive and asks you if you want to continue.  
-If you continue, it deletes all the files on your computer except the rom folder which is read-only.  
  
2nd Part:  
-Writing your current branch in the /data/zpm folder.  
-Creating all the directories.  
-Copying the content of /rom/programs into /bin/ccUnchanged and deletes all the reimplemented programs.  
-Downloading the system API, load it and perform a system update. This download all zOS programs and APIs.  
-Creating the usernumber and userlist in /data/usrdata. The 2 files are essential for user management.  
  
3rd Part:  
-Ask you to set the computer's name and set it.  
-Ask you to set the root password  
-Ask you to set the first user's name  
-Ask you to set the first user's password  
-Reboot the computer  
  
# 2. Usage  
## 2.1 The Interface  
zOS uses a command line based interface, called zsh (or zShell). As of 0.2 it looks like this:  

![Imgur](http://i.imgur.com/Jm8hRvq.png)  
  
## 2.2 The Directories  
Here's a brief description of the system directories. zOS 0.2 contains the following directories :  
> /api : Contains the system's APIs  
> /bin : Contains the system's programs  
> /bin/ccUnchanged : Contains craftOS programs which are not reimplemented.  
> /bin/hidden : Contains the system's programs which don't have to be launched from the shell (such as login)  
> /data : Contains the system's data files (such as the user list).  
> /home : Contains the users' personal folders.  
> /root : Root's personal folder  
> /tmp : Currently an empty folder. In the future, all files in that folder will be deleted on system shutdown.
> /usr : the user made program folder. Contains :  
> /usr/api : User made APIs.  
> /usr/bin : User made programs.  
> /usr/data : User made programs' data.  
  
## 2.3 The programs  
For a complete list of programs see here : list of programs / list of APIs.  
  
# 3. Versions  
See here.