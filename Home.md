# Getting Started

1) If it is not already installed, install java 7 on the system that will host this application.

1.5) If you are updating media beaver, as opposed to installing it for the first time, remove the existing mediabeaver database.  Go to your user directory and delete MediaBeaver.h2.db and MediaBeaver.lock.db. Under linux this directory should be your home directory in windows it will be C:\Users\{user}\.

2) Get the latest version of the source

3) Use Maven to run a **clean install** on the mediaBeaver project (the parent project)

4) place **{path to source}\mediabeaver\MediaBeaver\MediaBeaverServer\target\mediaBeaverServer-0.0.1-SNAPSHOT.war** and **{path to source}\mediabeaver\MediaBeaver\MediaBeaverServer\target\mediaBeaverCli-0.0.1-SNAPSHOT.jar** 
on the target system.

7) navigate to the directory containing **mediaBeaverServer-0.0.1-SNAPSHOT.war**

8) execute **java -jar mediaBeaverServer-0.0.1-SNAPSHOT.war -start** (this will start the web app)

9) Goto **http://{ip address of your host}:8081/configuration**.  you should see the page below.  

![mbInitialisePage.png](https://github.com/Ib01/MediaBeaver/blob/master/Images/mbInitialisePage.png)

10) Modify the paths to suit. You are now ready to start Managing your media collection.  a list of common media managment tasks you may wish to perform are below.




