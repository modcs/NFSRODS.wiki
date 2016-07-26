### This tutorial intends to build the NFSRODS tool from the source code.   
### It is assumed that you already downloaded (or git cloned) the source code.


First, you should install the following dependencies:     


_iRODS dependencies:_    
irods-icommands-4.1.7  
irods-dev-4.1.7  
irods-runtime-4.1.7  


The user must invoke the **iinit** icommand and setup the iRODS environment.
Then two scenarios are possible, to use a rods admin account or not:

**Scenario 1-** If the user provides a rods admin account, then it will be possible to mount the public collection from all NFS users. Additionally, if the PAM configuration is used (see appendix), then each NFS user will also have access to their respective private iRODS collections.  

_Example:_ 
On the NFSRODS machine, the **iinit** command was setup with the rods admin account "rods". Now, on the client machine, if the user logged into the OS is "joker" then it is possible to mount the public iRODS collection. And also it is possible to mount the Joker's private collection.    

**Scenario 2-** If the user provides a common iRODS account, then it will be possible to mount the public collection from all NFS users, and also mount just his own private iRODS collection (see appendix), but his private collection will only be allowed to mount if the same NFS user as the common iRODS account is trying to mount.   


_Example:_
 On the NFSRODS machine, the **iinit** command was setup with the user "jane". Now, on the client machine, if the user logged into the OS is "joker" then it is possible to mount the public iRODS collection. But it is not possible to mount the Jane's private collection because the user logged into the client OS is not "jane"; As well as it is not possible to mount Joker's private collection because Jane is not allowed to access Joker's collection.    


After that, please install the following dependencies:  

The following commands _assumes an Ubuntu_ compatible distribution:

`sudo apt-get install build-essential` 

`sudo apt-get install libcurl4-nss-dev` 

`sudo apt-get install libssl1.0.0` 

`sudo apt-get install libssl-dev` 

`sudo apt-get install libboost-all-dev` 

`sudo apt-get install rpcbind` 

`sudo apt-get install nfs-common` 

`sudo apt-get install flex` 

`sudo apt-get install bison` 

`sudo apt-get install qt4-qmake` 
    


Now the user **must** run the following commands inside the _root project's directory_:   


`qmake -spec linux-g++-64 CONFIG+=debug CONFIG+=declarative_debug CONFIG+=qml_debug NFSRODS.pro`     

`make`   


### Now, before running the executable "NFSRODS", the user must configure two files:    

The first file sets the Zone name and sets if the clients will or not be able to mount their private collections. The file must be saved inside the home user's folder and the name must be ".nfsrods-config.json", example of the path and the file content:     


_/home/mike/.nfsrods-config.json_   



**File content:**


_{_  

   _"irods_zone": "tempZone",_  

   _"use_private_collection": false_  

_}_


### Now the user must setup the /etc/exports file.   

In the exports file, the user will add the paths to be exported. If any of the paths contains the substring "public", then the NFSRODS will automatically map that specific path to the iRODS public collection. Otherwise, if in the previous configuration file (.nfsrods-config.json) the user set the "use_private_collection":true, then the NFSRODS will map the path to the respective private collection. But if the "use_private_collection" was set to false, then all paths in the exports file will be mapped to the public collection.   


Example /etc/exports :   


_/home/mike/server 192.168.56.0/255.255.255.0(rw)_

_/home/mike/public 192.168.56.0/255.255.255.0(rw)_   


In this example, the first path will be mapped to private collections; the second path will be mapped to the iRODS public collection (because it contains the substring "public" ).   

Now that we already configured those two files, we are ready to run NFSRODS. Run the executable:  

`./NFSRODS`   



***

To test, the user may login into a client machine and mount the public collection with the following command (according to our configuration above):  

`sudo mount.nfs nfsrodshost:/home/mike/public /mnt/`   

With the command above, the client mounts the public collection into the /mnt/ directory.   

***

[Appendix](https://github.com/modcs/NFSRODS/wiki/Appendix)