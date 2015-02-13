Media format paths define how media files are structured and named in your library. Defining a format path is not for the faint hearted so if you are uncomfortable with doing anything remotely techy or script like ABORT NOW.  

The basic structure of a format path is as follows: 

**Free text {Media Variable}.Function()** ... repeat and rinse

A media variable is a place holder for some media data, a movie name or episode number for example. These place holders will be replaced by the data they reference when a media path is constructed. A function transform the thing it is appended to (see below for a list of variables applicable to different media types). A function can be appended to another function or to a media variable. You can chain together as many functions to a media variable as you like (again see below for a list of available functions). free text will be added to a path as is. 

An example of a media format string that could be applied to movies is shown below:

**{MovieName}.normalizeSpace()({ReleaseDate})\\{MovieName}.normalizeSpace()({ReleaseDate})**

In the above example the resulting path will contain the movie name which will be 