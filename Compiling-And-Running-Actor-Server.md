Assuming you have installed all the necessary prerequisites, if not please see the previous page.
## Clone Actor Server
```
git clone https://github.com/actorapp/actor-platform.git
```
## Compiling Debian Sources
Compiling debian sources is a great way to use the server , since actor will start the service automatically. and you dont need to manually start it. To archive this do the following
```
cd actor-platform/actor-server/
sbt debian:packageBin
```
this will start building and compiling a debian package. please note, during the building process you will see some errors(while writing this wiki). Try and try rebuilding again until it builds successfully without any errors.   

After everything is done , actor will create a debian file in the _target_ _folder_ . The full path will look something like this
```
actor-platform/actor-server/target
```
go inside the folder and you will find ``` actor_x.x.x_all.deb ``` . Where x represents the current version of the server.

now install the debian package by running
```
sudo dpkg -i actor_x.x.x_all.deb
 ````
Thats it. actor will display a log to show you where the files have been installed to and the server will begin to run.
In any case to start the service do this 
```
sudo service actor restart
```
## Compiling From Sources