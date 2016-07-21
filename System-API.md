The system API is mainly used to keep your system up to date It's also used to load api located in /api easier.  
Source code : <https://github.com/Zac13422/zOS/blob/master/api/system>    

> Summary :  
> [[1. Functions | System-API#1-functions]]  
> [[1.1 system.update() | System-API#11-systemupdate]]  
> [[1.2 system.loadSysAPI(api) | System-API#12-systemloadsysapiapi]]  
> [[1.3 system.loadAllSysAPI() | System-API#13-systemloadallsysapi]]  
> [[2. Changelog | System-API#2-changelog]]  


# 1. Functions  

## 1.1 system.update()  
The update function is used to keep your system up to date. Currently it downloads all the system files.
It's composed of a Download function which is used to update one file, based on your branch. This function is called for each file present in the function. As of 0.2 the update function is called with the update program located in /bin .  


## 1.2 system.loadSysAPI(api)  
This function is pretty useful as it load the API passed as parameter as long as it's located in /api . If the API doesn't exist, it displays an error message.  

## 1.3 system.loadAllSysAPI()  
This function gathers all APIs located in /api directory and load them with system.loadSysAPI within a for loop.  

# 2. Changelog  
  
0.2 : Introduced the branch system.  
0.1 : Introduced.