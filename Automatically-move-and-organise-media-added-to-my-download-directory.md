The mediaBeaverCli jar enables you to move all media files found in your download directory to your media library. mediaBeaverCli will additionally rename and structure your files appropriately. 

By default Media Beaver renames, organises and structures your media files as follows:

* TV shows: **{TV Root directory specified in [your configuration](https://github.com/Ib01/MediaBeaver/wiki/Configure-Media-Beaver)}\\{Series Name}\\Season {Season Number}\\{Series Name} S{Season Number}E{Episode Number}.{file extension}**. An example of a TV episode structured in this way would be: **TV Shows\\Game Of Thrones\\Season 1\\Game Of Thrones S01E03.mkv**

* Movies: **{Movie Root directory specified in [your configuration](https://github.com/Ib01/MediaBeaver/wiki/Configure-Media-Beaver)}\\{Movie Name}({Movie Year})\\{Movie Name}({Movie Year}).{file extension}**. An example of a movie structured in this way would be: **Movies\\Iron Man (2013)\\Iron Man (2013).mkv**

Note: you can change this default structure to pretty much anything you desire by modifying the [media format paths for your TV shows and movies](https://github.com/Ib01/MediaBeaver/wiki/How-to-Set-Media-Format-Paths).

mediaBeaverCli identifies your media by searching media services for metadata using a thumbprint of your media files.

Follow the instructions below to automatically move and organise media files in your download directory:
 
1) Ensure that you have [installed and configured Media Beaver](https://github.com/Ib01/MediaBeaver/wiki) on the target system.

2) Execute the following command from your choice of scheduler such as the Windows Scheduler, under Windows, or from CRON if you are using a Linux OS:

**java -jar {path to the mediaBeaverCli tool}\mediaBeaverCli-0.0.1-SNAPSHOT.jar -move**

Tip for non-windows users: the user you execute the above command as must have access to the Media Beaver database, generally located under the user's home directory who had initially configured Media Beaver.