Media Beaver enables you to automatically move media files that are added to your download directory to a relevant media directory, to either your nominated Movie directory or TV Episode directory. Additionally Media Beaver will rename and structure your files appropriately.

By default Media Beaver renames, organises and structures your media files as follows:

* TV shows: {Nominated TV Episode Directory}\\{Series Name}\\Season {Season Number}\\{Series Name} S{Season Number}E{Episode Number}.{file extension}. An example of a TV episode structured in this way would be: TV Shows\\Game Of Thrones\\Season 1\\Game Of Thrones S01E03.mkv

* Movies: {Nominated Movie Directory}\\{Movie Name}({Movie Year})\\{Movie Name}({Movie Year}).{file extension}. An example of a movie structured in this way would be: Movies\\Iron Man (2013)\\Iron Man (2013).mkv

Note: you can change this default structure to pretty much anything desire (more information to come soon).

Follow the instructions below to automatically move and organise media files in your download directory:
 
1) To move and organise all media content in your download directory execute the following command as and when desired: 

**java -jar {path to the mediaBeaverCli tool}\mediaBeaverCli-0.0.1-SNAPSHOT.jar -move**

You could execute this command from a CRON Job, the Windows Scheduler ... any tool you desire. The choice is yours.
