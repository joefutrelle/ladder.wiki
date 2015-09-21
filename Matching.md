## Matching: filtering

Matching serves two important purposes in Ladder:

1. filtering candidate solutions by testing them against patterns
1. extracting information from variables by searching for patterns in variable values

We'll start with filtering. The simplest filtering expression is a test statement. In this example, a month and day is generated, and then dates that don't occur on the calendar (such as February 31st) are filtered out with test:

```xml
<rule name="main">
  <var name="month">
    <val>February</val>
    <val>March</val>
    <val>April</val>
  </var>
  <var name="day">
    <val>29</val>
    <val>30</val>
    <val>31</val>
  </var>
  <var name="monthday">${month} ${day}</var>
  <test var="monthday" ne="February 30"/>
  <test var="monthday" ne="February 31"/>
  <test var="monthday" ne="April 31"/>
</rule>
```

test supports the following attributes, with the following meanings:

* eq: equal
* ne: not equal
* gt: greater than
* lt: less than
* ge: greater than or equal to
* le: less than or equal to

> Note: comparison operations work properly on numbers even if the numbers have leading zeros or other formatting that would make a string comparison fail.

The script above produces the following solutions:

```
Solution 1 {
     day: "29" 
   month: "February" 
monthday: "February 29" 
}
Solution 2 {
     day: "29" 
   month: "March" 
monthday: "March 29" 
}
Solution 3 {
     day: "30" 
   month: "March" 
monthday: "March 30" 
}
Solution 4 {
     day: "31" 
   month: "March" 
monthday: "March 31" 
}
Solution 5 {
     day: "29" 
   month: "April" 
monthday: "April 29" 
}
Solution 6 {
     day: "30" 
   month: "April" 
monthday: "April 30" 
}
```

Why is this? The first part of the script generates nine bindings for monthday, including "February 30" and "April 31", but each of those bindings has to pass all three tests before the script reaches the bottom of the rule and allows the rule to generate a solution.

Filtering can also be accomplished with regular expressions.

> About regular expressions: Regular expressions are a complex language for finding patterns in strings. Describing that language is beyond the scope of this tutorial, but because Ladder can take advantage of regular expressions, if you are unfamiliar with them you should familiarize yourself with them using a tutorial such as RegexOne or a book such as Mastering Regular Expressions.

To use regular expression matching to filter the previous example, we can rewrite it like this:

```xml
<rule name="main">
  <var name="month">
    <val>February</val>
    <val>March</val>
    <val>April</val>
  </var>
  <var name="day">
    <val>29</val>
    <val>30</val>
    <val>31</val>
  </var>
  <var name="monthday">${month} ${day}</var>
  <match var="monthday" pattern="(February 2.|April .[^1]|March ..)"/>
</rule>
```

In addition to matching variables, you can match against values, in which you can do interpolation. This eliminates the need for a separate "monthday" variable in the previous example, which can be rewritten as:

```xml
<rule name="main">
  <var name="month">
    <val>February</val>
    <val>March</val>
    <val>April</val>
  </var>
  <var name="day">
    <val>29</val>
    <val>30</val>
    <val>31</val>
  </var>
  <match value="${month} ${day}" pattern="(February 2.|April .[^1]|March ..)"/>
</rule>
```

Regular expressions are concise, but they can be difficult to read. Ladder includes a number of facilities for simplifying constructing regular expressions, such as allowing interpolation in pattern attributes and the timestamp pattern type for matching string representations of dates and times.

## Matching: binding

If you're waiting to learn about regular expressions, stop waiting and learn the basics before reading this lesson, because it will make the example much easier to understand. In this example, the main rule takes a URL and finds the hostname part of the URL. For example, the hostname part of http://www.google.com/calendar is www.google.com.

To do this, our rule will use a regular expression that specifies a "group" that matches the hostname part, and then will use the groups attribute to bind a variable to whatever matched that group:

```xml
<rule name="host">
  <match var="url" pattern="https?://((\w+\.)*\w+)/.*" groups="hostname"/>
</rule>
```

now when we invoke the rule from the command line, we can bind url to some URL we want to process, and the rule will be invoked with that binding in place. That allows us to pass arguments to a rule, something that will be covered in more detail below. If we run

```
python ladder myrule.xml host url=http://www.google.com/calendar
```

we will get this result:

```
Solution 1 {
hostname: "www.google.com" 
     url: "http://www.google.com/calendar" 
}
```

Groups are very handy for parsing strings that are in various formats. This rule extracts the last name and first name of a person's full name:

```xml
<rule name="firstlast">
  <match var="fullname" pattern="(\w+) (\w+)" groups="first last"/>
</rule>
```

and can be invoked like this:

```
python ladder firstlast.xml firstlast fullname="Joe Futrelle"
```

to generate:

```
Solution 1 {
   first: "Joe" 
fullname: "Joe Futrelle" 
    last: "Futrelle" 
}
```

But the following doesn't work:

```
python ladder firstlast.xml firstlast fullname="Futrelle, Joe"
```

which generates no solutions. To allow for both possibilities, we first need a regular expression that matches the second case. If you know regular expressions, that's easy:

```xml
<rule name="lastfirst">
  <match var="fullname" pattern="(\w+), (\w+)" groups="last first"/>
</rule>
```

Note that the order of last and first is different in the groups list. Order matters in the groups list--in fact, it's all-important and is one of the first places you should look if you're not getting the bindings you expect. Now we can invoke the rule as above and get:

```
Solution 1 {
   first: "Joe" 
fullname: "Joe Futrelle" 
    last: "Futrelle" 
}
```

But what happens if we go back to giving it "Joe Futrelle" again, instead of "Futrelle, Joe". Now it generates no solutions. To solve this problem we need to tell Ladder to generate a solution if either pattern matches. We can do this with [Boolean Expressions](Boolean expressions, hits and misses).

## Matching: splitting

Matching allows group variables to be bound to parts of a string that match parts of a pattern. But what if the string contains an undetermined number of segments that are separated by some pattern? (For example, a comma-delimited list of unknown length?) Ladder provides the `split` operator to do that. `split` is normally used by specifying a pattern and then a single group to repeatedly assign to each segment. For example, the following script:

```xml
<rule name="top" include="word">
  <var name="sentence">Punctuation: it's important, and hard, to parse!</var>
  <split var="sentence" pattern="[^\w']*" group="word"/>
  <test var="word" ne=""/>
</rule>
```

produces the following solutions:

```
Solution 1 {'word': 'Punctuation'}
Solution 2 {'word': "it's"}
Solution 3 {'word': 'important'}
Solution 4 {'word': 'and'}
Solution 5 {'word': 'hard'}
Solution 6 {'word': 'to'}
Solution 7 {'word': 'parse'}
```