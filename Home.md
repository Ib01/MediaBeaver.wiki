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

10) Modify your data to suit.

If you followed step 6 above the app should already be populated with default data.  All you need to change to get started on a windows system are the **TV Root** and **Movie Root** paths (point these paths to wherever you keep your movies and TV shows). If you are using linux or Mac you will also need to change the path separators in the **Movie Path** and **Episode Path** fields. See below for details about these fields.

By default the application uses the following structure for TV shows: **{Series Name}\Season {Season Number}\\{Series Name} S{Season Number}E{Episode Number}**; and the following for Movies: **{Movie Name}({Movie Year})\\{Movie Name}({Movie Year})**. Notice that the file extension is not included in the path.  Examples of files structured like this include: **Game Of Thrones\Season 1\Game Of Thrones S01E03.mkv**, **Iron Man (2013)\Iron Man (2013).mkv**

you can change this structure to whatever you desire.  At present the following variables can be used in movie paths: **MovieName**, **ReleaseDate**; and the following can be used in episode paths: **SeriesName**, **SeasonNumber**, **EpisodeNumber**, **EpisodeName**. These variables will be populated with data acquired using TVDB, TMDB and Open Subtitles.  You can parse these values before they are added to the path using various methods. These methods will need to be appended to the variable and can be chained.  for example **{SeasonNumber}.Trim().LeftPad("2","0")** will get the Season Number for your file from TVDB and will then trim and left pad the acquired value with 0s before adding the value to your path.  The Path Text boxes have Auto Complete on them so you will be prompted with appropriate variables and methods to use as you type.

11) Hit Save

12) to move media on your file server / pc navigate to the directory containing **mediaBeaverCli-0.0.1-SNAPSHOT.jar** and execute **java -jar mediaBeaverCli-0.0.1-SNAPSHOT.jar -move**. Please note the lifecycle is start, move, finish. So a way to implement this would be to either run this via a scheduled task/cron or run this after the new files have been created.