Unlike strings or numbers, information about dates and times is represented in a variety of formats that can be cumbersome to parse. Unfortunately, not all timestamp information conforms to easy-to-use standards such as ISO 8601. Ladder makes it possible to parse a variety of date and time formats without having to use specialized libraries. Instead, it uses a simplified regular expression syntax for many typical cases.

Consider the data file from the previous example, log.csv:

```
"2013-12-22T10:23:42Z",40.1,
"2013-12-22T10:23:43Z",40.0,
"2013-12-22T10:23:44Z",39.8,
"2013-12-22T10:23:45Z",-999,instrument failure
"2013-12-22T10:23:47Z",40.3,
```

In this example, we use the timestamp attribute of match to separate the ISO 8601 timestamp into its components:

```xml
<rule name="main">
  <csv file="log.csv" vars="time temperature comments"/>
  <match var="time" timestamp="yyyy-mm-ddTHH:MM:SSZ"/>
</rule>
```

Running this produces solutions such as:

```
Solution 4 {
         HH: "10" 
         MM: "23" 
         SS: "45" 
   comments: "instrument failure" 
         dd: "22" 
         mm: "12" 
temperature: "-999" 
       time: "2013-12-22T10:23:45Z" 
       yyyy: "2013" 
}
```

What just happened? We didn't use a regular expression, and we didn't use vars to bind any variables, but we still got bindings for each of the timestamp's components. What happened is that we actually did use a regular expression; namely the following one:

`(?P<yyyy>[0-9]{4})-(?P<mm>0[1-9]|1[0-2])-(?P<dd>0[1-9]|[1-2][0-9]|3[0-1])T(?P<HH>[0-1][0-9]|2[0-3]):(?P<MM>[0-5][0-9]):(?P<SS>[0-5][0-9])Z`

but Ladder constructed this regular expression for us from the timestamp attribute. When you use the timestamp attribute, the following strings have special meaning and result in a binding to a like-named variable for every successful match:

* yyyy - four-digit year between 0000 and 9999
* mm - two-digit month between 01 and 12
* dd - two-digit day of month between 01 and 31
* YYY - three-digit day of year between 001 and 366
* HH - two-digit hour between 00 and 23
* MM - two-digit minute between 00 and 59
* SS - two-digit second between 00 and 59
* sss - milliseconds between 0 and 999 (will accept 1-3 digits)

Any other parts of the timestamp pattern will be treated just as they are in ordinary regular expressions. So we can combine timestamp patterns and constructs we're familiar with from the pattern attribute. For example the following rule

```xml
<rule name="main">
  <var name="line">04/07/2012 07:13 Departed</var>
  <match var="line" timestamp="mm/dd/yyyy HH:MM (\w+)" groups="event"/>
</rule>
```

Generates the following solution:

```
Solution 1 {
   HH: "07" 
   MM: "13" 
   dd: "07" 
event: "Departed" 
 line: "04/07/2012 07:13 Departed" 
   mm: "04" 
 yyyy: "2012" 
}
```

Even though it's possible to mix regular expression patterns and timestamp-style patterns like this, it can sometimes make the regular expressions harder to write, especially if you need to use a pattern like "HH" or one of the other shortcuts in your regular expression. For this reason it is often less error-prone to write an example such as the one above like this, where you first separate the date and time information from the rest of your data, and just use match timestamp on the date and time data:

```xml
<rule name="main">
  <var name="line">04/07/2012 07:13 Departed</var>
  <match var="line" pattern="(.*) (\w+)" groups="ts event"/>
  <match var="ts" timestamp="mm/dd/yyyy HH:MM"/>
</rule>
```

In addition to date and time patterns, the timestamp pattern provides a couple of other shortcuts, which can be convenient but can also be confusing if not used properly--so it's best to try to avoid using them in long, complex patterns.

* . - matches a literal period (does not bind)
* \\. - matches any character, as in an ordinary regular expression (does not bind)
* 333 (or any digit any number of times) - binds a variable called n{digit} to match a fixed-length string of digits. For instance timestamp="44" matches "51" and "01" but not "2" or "481", and will bind n4 to whatever matches
* # - matches a string of digits of any length (does not bind)
* .ext - matches a file extension, and binds "ext" to the extension (without the period)
* any - equivalent to ".*" in an ordinary regular expression (does not bind)

any of the non-binding cases can be made to bind using parentheses and an associated variable name in the groups attribute, as with ordinary regular expression patterns.

> Note: the timestamp attribute does not match two-digit years, month names or abbreviations, single-digit month and day names, AM/PM indications for 12-hour time representations, time zone names, or zero-based day or month indications. Many of these are non-standard, and should not be used, but if you need to handle data that uses them, you can use ordinary regular expressions to extract and/or disambiguate the relevant information.