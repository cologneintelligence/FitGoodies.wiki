#Processing files

FitGoodies allows testers to analyze the content of flat file databases and XML files.

## Selecting files

FitGoodies support blurry file selection. A file can be selected by a given path and a pattern which is provided as a regular expression. You can also specify the encoding, which is used to read a file.

To select a text file in /tmp, use:

<table>
<tr><td> fitgoodies.file.FileFixture </td><td> 
</td></tr><tr><td> directory </td><td> /tmp 
</td></tr><tr><td> pattern </td><td>.*\.txt 
</td></tr><tr><td> encoding </td><td> utf-8 
</td></tr></table>

Every fixture that inherits AbstractFileFixture (```CSVFileRecordFixture```, ```DelimiterFileRecordFixture```, ```FixedLengthFileRecordFixture```, ```XMLFileFixture```) now uses the first text file in /tmp. You can override this behavior using the [[TableParameters]] _directory_, _pattern_ and _encoding_. Instead of _directory_ and _pattern_, _file_ can be used to specify an exact path name. See the next sections for examples.

## Processing XML-Files

Let's assume we have the following file.

```
<?xml version="1.0" encoding="utf-8" standalone="no"?>
<shelf>
        <book id="0">
                <author>Vincent Massol, Ted Husted</author>
                <title>JUnit in Action</title>
                <isbn>1930110995</isbn>
                <price>26.37</price>
        </book>
        <book id="1">
                <author>Steve Loughran, Erik Hatcher</author>
                <title>Ant in Action</title>
                <isbn>193239480X</isbn>
                <price>31.49</price>
        </book>
</shelf>
```

FitGoodies can process them using XPath-Expressions. Using this way, you can inspect the leaves of the resulting DOM tree. Here is an example:

<table>
<tr><td> fitgoodies.file.XMLFileFixture </td><td> file=demo-output/bookshelf.xml 
</td></tr><tr><td> /shelf/book[@id=1]/author </td><td> Steve Loughran, Erik Hatcher 
</td></tr><tr><td> /shelf/book[1]/isbn </td><td> 1930110995 
</td></tr></table>

At the moment, only the second column supports [[CrossReferences]].

## Processing files with separators

### Processing CSV files

CSV files are "comma separated values" or "character separated values". Read more about them in [Wikpedia](http://en.wikipedia.org/wiki/Comma-separated_values).

An example CSV file looks like this:

```
"Hello World","This is cell 2","This is row 1"
This is row 2,"This -> "", is crazy",42
```

This fixture checks the file:

<table>
<tr><td>fitgoodies.file.CSVFileFixture </td><td> pattern = \d+\.csv </td><td> 
</td></tr><tr><td> Hello World </td><td> This is cell 2 </td><td> This is row 1 
</td></tr><tr><td> This is row 2 </td><td> This -&gt; "", is crazy </td><td> 42 
</td></tr></table>

The CSVFileFixture supports two additional [[TableParameters]]: _delimiter_ and _mask_. If not set, _delimiter_, which separates records, defaults to comma (,) and _mask_, which is used to mask delimiters, defaults to the double quote character (").

If you expect an empty CSV file, then write the fixture like:
<table>
<tr><td>fitgoodies.file.CSVFileFixture </td><td> pattern = \d+\.csv </td><td> 
</td></tr>
<tr><td></td></tr>
</table>

### Processing more simple files

If the masking of delimiters is not needed, FitGoodies also provides the DelimiterFileRecordFixture. It takes one [parameter](TableParameters): _delimiter_.

The above example, transformed:

```
Hello World&This is cell 2&This is row 1
This is row 2&This -> "", is crazy&42
```

<table>
<tr><td> fitgoodies.file.DelimiterFileRecordFixture</td><td> delimiter=&amp; </td><td> 
</td></tr><tr><td> Hello World </td><td> This is cell 2 </td><td> This is row 1 
</td></tr><tr><td> This is row 2 </td><td> This -&gt; "", is crazy </td><td> 42 
</td></tr></table>

### Processing fixed length records

Lets take the book example again. This time, we don't store them in XML but in a text file with a fixed record length.

```
0    1930110995     JUnit in Action       Vincent Massol, Ted Husted         26.37
1    193239480X     Ant in Action         Steve Loughran, Erik Hatcher       31.49
```

The record with is defined as:

* the id: 5 chars
* the ISBN: 15 chars (yeah, this is nonsense)
* the title: 22 chars (we only have books with small titles ;-) )
* the author(s): 35 chars
* the price: 5 chars 

In addition, the records are separated by newlines, which have no meaning, so we want to skip newlines at the end of records:

<table>
<tr><td> fitgoodies.file.FixedLengthFileRecordFixture </td><td> file=bookshelf.txt </td><td> skipEOL=true </td><td> </td><td> 
</td></tr><tr><td> 5 </td><td> 15 </td><td> 22 </td><td> 35 </td><td> 5 
</td></tr><tr><td> 0 </td><td> 1930110995 </td><td> JUnit in Action </td><td> Vincent Massol, Ted Husted </td><td> 26.37 
</td></tr><tr><td> 1 </td><td> 193239480X </td><td> Ant in Action </td><td> Steve Loughran, Erik Hatcher </td><td> 31.49 
</td></tr></table>

_skipEOL_ is the only [parameter](TableParameters) of this fixture, it defaults to false.
