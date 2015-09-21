## Path

In addition to generating and testing strings, Ladder can generate and test pathnames. This is done using the `path` statement. path can be used in two different ways:

1. testing whether a file with a given pathname exists
1. listing all files that match a specific pattern

We'll start with testing for the existence of files. Suppose that we're looking for the file /etc/myapp.conf. That is this simple:

```xml
<rule name="main">
  <path match="/etc/myapp.conf"/>
</rule>
```

If the file exists, this rule will generate a solution; otherwise it will not. The utility of this comes when we interpolate variables into the match expression. For example, given a variable called "my_img" whose value is pathname of a file with a "jpg" extension, this rule tests to see if there's a corresponding file with the same name but a "txt" extension:

```xml
<rule name="main">
  <match var="my_img" pattern="(.*)\.jpg" groups="no_ext"/>
  <path match="${no_ext}.txt"/>
</rule>
```

If instead of looking for a specific file whose name we know, we want to list any file whose pathnames match a specific pattern, we can use filename globbing to do that. Filename globbing is a pattern language, like regular expressions but much simpler, that allows you to use "wildcards" in a pathname so that only part of the pathname needs to match. A simple filename globbing usage is to list a directory--we saw one of those in the examples above. This next example finds all files with the extension '.conf' that are one directory level down from /etc. When globbing, you can specify the variable to hold the matching pathname using the var attribute.

```xml
<rule name="main">
  <path var="conf_file" match="/etc/*/*.conf"/>
</rule>
```

On my system this generates 150 solutions, such as:

```
Solution 4 {'conf_file': '/etc/initramfs-tools/initramfs.conf'}
Solution 5 {'conf_file': '/etc/dbus-1/system.conf'}
Solution 6 {'conf_file': '/etc/dbus-1/session.conf'}
Solution 7 {'conf_file': '/etc/modprobe.d/blacklist-firewire.conf'}
```

## Reading lines from a file

In addition to finding files, Ladder can read files, at least if they are text files (binary data is usually handled outside of Ladder by specialized code). The simplest way to do this is with the lines statement, which successively binds a variable to each line in the file. For example suppose I have the following file called "log.dat":

```
2013-12-22T10:23:42Z 40.1
2013-12-22T10:23:43Z 40.0
2013-12-22T10:23:44Z 39.8
2013-12-22T10:23:45Z -999
2013-12-22T10:23:47Z 40.3
```

If we give the following rule the pathname to that file in a variable called path, it generates one solution per line with one variable binding for the timestamp and one for the value:

```xml
<rule name="main">
  <lines var="line" file="${path}"/>
  <match var="line" pattern="(.*) (.*)" groups="timestamp value"/>
</rule>
```

```
python ladder lines.xml main path=log.dat
```

```
Solution 1 {
     line: "2013-12-22T10:23:42Z 40.1" 
     path: "log.dat" 
timestamp: "2013-12-22T10:23:42Z" 
    value: "40.1" 
}
Solution 2 {
     line: "2013-12-22T10:23:43Z 40.0" 
     path: "log.dat" 
timestamp: "2013-12-22T10:23:43Z" 
    value: "40.0" 
}
Solution 3 {
     line: "2013-12-22T10:23:44Z 39.8" 
     path: "log.dat" 
timestamp: "2013-12-22T10:23:44Z" 
    value: "39.8" 
}
Solution 4 {
     line: "2013-12-22T10:23:45Z -999" 
     path: "log.dat" 
timestamp: "2013-12-22T10:23:45Z" 
    value: "-999" 
}
Solution 5 {
     line: "2013-12-22T10:23:47Z 40.3" 
     path: "log.dat" 
timestamp: "2013-12-22T10:23:47Z" 
    value: "40.3" 
}
```

A simple extension to this rule allows us to discard values that are out of range:

```xml
<rule name="main">
  <lines var="line" file="${path}"/>
  <match var="line" pattern="(.*) (.*)" groups="timestamp value"/>
  <test var="value" ge="0"/>
</rule>
```

which will skip solution no. 4 above.

# Reading lines from a URL

`lines` works with URLs as well. Suppose we want to find out what time it is according to a web service. One such web service is available at earthtools.org. If you visit the URL http://www.earthtools.org/timezone/0/0 in a web browser, you'll see something like this:

```xml
<?xml version="1.0" encoding="ISO-8859-1" ?>
<timezone xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.earthtools.org/timezone.xsd">
  <version>1.0</version>
  <location>
    <latitude>0</latitude>
    <longitude>0</longitude>
  </location>
  <offset>0</offset>
  <suffix>Z</suffix>
  <localtime>10 Sep 2014 14:14:56</localtime>
  <isotime>2014-09-10 14:14:56 +0000</isotime>
  <utctime>2014-09-10 14:14:56</utctime>
  <dst>False</dst>
</timezone>
```

The value we want is on the line with the utctime tag. We can read all the lines returned from that URL and parse the one we want using this rule:

```xml
<rule name="main">
  <lines var="line" url="http://www.earthtools.org/timezone/0/0"/>
  <match var="line" pattern=".*&lt;utctime&gt;(.*)&lt;/utctime&gt;" groups="utc"/>
</rule>
```

Which, right now on my system produces this solution:

```
Solution 1 {
line: "  <utctime>2014-09-10 14:16:39</utctime>" 
 utc: "2014-09-10 14:16:39" 
}
```

If the web page cannot be loaded, the rule will not generate a solution.

> Note: this is not the most robust way of reading the response of the web service, because line breaks are not part of the syntax of the XML response.

# Reading CSV data

In addition to reading "raw" lines from a file, Ladder has special facilities for reading Comma Separated Values (CSV) files, which automatically handle many aspects of how CSV data is formatted.

For example, suppose we have the following CSV file, "log.csv":

```
time,temperature,comments
"2013-12-22T10:23:42Z",40.1,
"2013-12-22T10:23:43Z",40.0,
"2013-12-22T10:23:44Z",39.8,
"2013-12-22T10:23:45Z",-999,instrument failure
"2013-12-22T10:23:47Z",40.3,
```

Using the `csv` statement, we can generate a solution for each line of the CSV file. Ladder handles the header row, quotation marks around CSV values, and empty values such as most of the data in the "comments" column. Here's the rule:

```xml
<rule name="main">
  <csv file="log.csv"/>
</rule>
```

And here are its solutions:

```
Solution 1 {
   comments: "" 
temperature: "40.1" 
       time: "2013-12-22T10:23:42Z" 
}
Solution 2 {
   comments: "" 
temperature: "40.0" 
       time: "2013-12-22T10:23:43Z" 
}
Solution 3 {
   comments: "" 
temperature: "39.8" 
       time: "2013-12-22T10:23:44Z" 
}
Solution 4 {
   comments: "instrument failure" 
temperature: "-999" 
       time: "2013-12-22T10:23:45Z" 
}
Solution 5 {
   comments: "" 
temperature: "40.3" 
       time: "2013-12-22T10:23:47Z" 
}
```

Note that Ladder is not including the surrounding double quotes in the values of time, because double quoting is part of the CSV formatting of the data, and not part of the data itself.

Not all CSV data has headers. In that case you can specify what variable name to use for each column using the vars attribute. For example if log.csv contained this data:

```
"2013-12-22T10:23:42Z",40.1,
"2013-12-22T10:23:43Z",40.0,
"2013-12-22T10:23:44Z",39.8,
"2013-12-22T10:23:45Z",-999,instrument failure
"2013-12-22T10:23:47Z",40.3,
```

we could write this rule:

```xml
<rule name="main">
  <csv file="log.csv" vars="ts temp notes"/>
</rule>
```

which would generate solutions like this:

```
Solution 4 {
notes: "instrument failure" 
 temp: "-999" 
   ts: "2013-12-22T10:23:45Z" 
}
```

Like `lines`, `csv` also works with URLs.