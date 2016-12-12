Media format paths define how media files are structured and named in your library. Defining a format path is not for the faint hearted so if you are uncomfortable with doing anything remotely techy or script like ABORT NOW.  

The basic structure of a format path is as follows: 

**Free text {Media Variable}.Function1().FunctionN()** ... repeat and rinse

### Media Variables

A media variable is a place holder for some media data, a movie name or episode number for example. These place holders will be replaced by the data they reference when a media path is constructed. so when determining a path for the 2003 version of the movie Iron Man the following format path: **{MovieName}\bla** will be parsed to **Iron Man\bla**.

A variable must be surrounded with brackets and can have 0 or more functions appended to it. A list of variables currently available is shown below.

TV Episodes:

* SeriesName 
* SeasonNumber
* EpisodeNumber
* EpisodeName

Movies:

* MovieName
* ReleaseDate

This selection of variables will grow with future releases.

### Functions

A function transforms the thing it is appended to. A function can be appended to another function or to a media variable using a period. You can chain together as many functions to a media variable as you like enabling you to transform variables using multiple functions. 

The order in which functions transform a variable is from left to right. so in the following format path **{MovieName}.NormalizeSpace().LeftPad(2, "0")**, the MovieName variable will have extra white space removed first and will then have have left padding applied. This of-course could be done in reverse order by reordering the functions. Note that strings must be surrounded by quotes.

Once again if the concept of variables and functions is completely new to you then you might want to consider leaving your format paths at their default settings. 

Available functions are shown below. If you have done any scripting or development before many of these functions will be familiar to you. This list is expected to grow with future releases:

* **NormalizeSpace()**. This function reduces consecutive white space characters to a single white space character
* **LeftPad(size, "padStr")**. Adds padding to the left side of a variable. The size parameter determines the number of characters to use in the padding; padStr is the padding character to use.  
* **RightPad(size, "padStr")**. This function does the same as leftPad but applies padding to the right hand side of a variable
* **Capitalise()**. Converts all the white space separated words in a String into capitalised words, that is each word is made up of a title case character and then a series of lowercase characters.
* **Replace("regex", "replacement")**. Replaces the first instance of the regular expression with the replacement text.
* **ToUpper()**. Converts all characters to upper case.
* **ToLower()**. Converts all characters to lower case.
* **Substring(fromIndex, length)**. captures a substring starting at fromIndex and ending at fromIndex + length. Length is optional. if not supplied this funciton will take from the index to the end of the string
* **Trim()**. removes all whitespace from the start and end of the variable it is applied to. This function is now redundant as all data is trimmed by default.

### Free Text

Free text is simply any text that cannot be interpreted as either a variable or a function. Free text is added to the path constructed as is. 

Remember that a variable must be surrounded by brackets and functions can only be appended to other functions and variables. so in **bla {MovieName} .toLowerCase() bla** the function toLowerCase will be interpreted as free text as it is not directly appended to the variable with a period (i.e their is whitespace between } and .).

### Example

A full example of a media format string that could be applied to movies is shown below:

**{MovieName}.normalizeSpace()({ReleaseDate})\\{MovieName}.normalizeSpace()({ReleaseDate})**

In the above example the resulting path for a movie will be the movie name which will be parsed by the function normalizeSpace (which removes excess whitepace), followed by open bracket (this is free text) followed by the release date of the movie and a closed bracket (again free text), followed by a path seperator (free text), followed by this whole pattern over again. So if you were to construct a path for the 2003 version of iron man the resulting path would be:

Iron Man(2003)\Iron Man(2003).mkv

note that the extension of the file is added to the end of the path automatically and should not be specified in the format path.


	       			