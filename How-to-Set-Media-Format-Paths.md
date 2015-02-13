Media format paths define how media files are structured and named in your library. Defining a format path is not for the faint hearted so if you are uncomfortable with doing anything remotely techy or script like ABORT NOW.  

The basic structure of a format path is as follows: 

**Free text {Media Variable}.Function()**

Free text will be added to the path as is. Media variables are variables specific to the media type, so for a TV Show a media variable might be **Episode Number** or **Series Name** (see below for valid variables for different media types). A function transform the thing it is appended to. A function can be appended to another function or to a media variable. You can chain together as many functions to a media variable as you like. This whole pattern can be repeated as many times as you like. 

An example of a media format string is shown below:

{MovieName}.replaceAll("[/\?<>\\:\*\|\"\^]", " ").normalizeSpace()({ReleaseDate}.substring("0","4"))\
{MovieName}.replaceAll("[/\?<>\\:\*\|\"\^]", " ").normalizeSpace()({ReleaseDate}.substring("0","4"))
