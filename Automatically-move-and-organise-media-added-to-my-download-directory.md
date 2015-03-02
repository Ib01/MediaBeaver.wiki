The mediaBeaverCli jar enables you to move all media files found in your download directory to your media library. mediaBeaverCli will additionally rename and structure your files appropriately.

By default Media Beaver renames, organises and structures your media files as follows:

* TV shows: **{Nominated TV Episode Directory}\\{Series Name}\\Season {Season Number}\\{Series Name} S{Season Number}E{Episode Number}.{file extension}**. An example of a TV episode structured in this way would be: **TV Shows\\Game Of Thrones\\Season 1\\Game Of Thrones S01E03.mkv**

* Movies: **{Nominated Movie Directory}\\{Movie Name}({Movie Year})\\{Movie Name}({Movie Year}).{file extension}**. An example of a movie structured in this way would be: **Movies\\Iron Man (2013)\\Iron Man (2013).mkv**

Note: you can change this default structure to pretty much anything you desire by modifying the [media format paths for your TV shows and movies](https://github.com/Ib01/MediaBeaver/wiki/How-to-Set-Media-Format-Paths).

Follow the instructions below to automatically move and organise media files in your download directory:
 
1) Ensure you have set up [Ensure that you have installed and configured Media Beaver ](https://github.com/Ib01/MediaBeaver/wiki)
2) Execute the following command from your choice of scheduler such as the Windows Scheduler, under Windows, or from CRON if you are using a Linux OS:

**java -jar {path to the mediaBeaverCli tool}\mediaBeaverCli-0.0.1-SNAPSHOT.jar -move**
