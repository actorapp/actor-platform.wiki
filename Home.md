# Building With Ubuntu 14.04
<br /><br />
In order to install actor server on ubuntu 14.04 you will need to have oracle java 8 (JDK 8 ) , Postgres 9.4 or later , Sbt(scala sbt). Lets get started now :).
<br />

The easiest way to install jdk is via ppa
<br />
```sudo add-apt-repository ppa:webupd8team/java```
<br />
```sudo apt-get update```
<br />
```sudo apt-get install oracle-java8-installer```
<br />

_now lets install postgres 9.4_
<br />
```sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" >>/etc/apt/sources.list.d/pgdg.list'```
<br />
```wget -q https://www.postgresql.org/media/keys/ACCC4CF8.asc -O - | sudo apt-key add -```
<br />
```sudo apt-get update```
<br />
```sudo apt-get install postgresql postgresql-contrib```
<br />
postgres is installed and ready for use now. in order to connect to postgres do this ```sudo su - postgres``` then ``` psql ```
<br /><br />

_now lets install Sbt_
<br /><br />
```echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list```
<br />
```sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 642AC823```
<br />
```sudo apt-get update```
<br />
```sudo apt-get install sbt```
<br />
Thats it. you can now clone actor-server and compile