zOS Installer is the program used to install zOS on your computer. It uses a command-line interface as of 0.2.  
  
> Summary  
> [[1. Install process | zOS-Installer#1-install-process]]  
> [[1.1 Part 1 | zOS-Installer#11-part-1]]  
> [[1.2 Part 2 | zOS-Installer#12-part-2]]  
> [[1.3 Part 3 | zOS-Installer#13-part-3]]  
  
# 1. Install process  
  
As of 0.2 the installer does the following things :  
  
## 1.1 Part 1  
  
-Ask you if you want to use the testing branch.  
-Warning you that zOS format the entire hard drive and asks you if you want to continue.  
-If you continue, it deletes all the files on your computer except the rom folder which is read-only.  
  
## 1.2 Part 2  
  
-Writing your current branch in the /data/zpm folder.  
-Creating all the directories.  
-Copying the content of /rom/programs into /bin/ccUnchanged and deletes all the reimplemented programs.  
-Downloading the system API, load it and perform a system update. This download all zOS programs and APIs.  
-Creating the usernumber and userlist in /data/usrdata. The 2 files are essential for user management.  
  
## 1.3 Part 3  
  
-Ask you to set the computer's name and set it.  
-Ask you to set the root password  
-Ask you to set the first user's name  
-Ask you to set the first user's password  
-Reboot the computer  