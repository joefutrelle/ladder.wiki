## Blocks

So far we've seen a lot of empty XML elements in a row in each rule. But most Ladder statements can contain other statements which are treated as an _anonymous local block_, or in other words, a rule without a name. This is especially useful inside of boolean expressions such as `first` or `any`, where each sub-expression affects the behavior of the enclosing boolean expression. For example suppose I have the following two rules, one of which matches phone numbers with area codes, but rejects 900 numbers, and the other of which matches phone numbers without area codes, but rejects numbers with the prefix "555":

```xml
<namespace name="phone">
  <rule name="longDistance">
    <match var="number" pattern="\(?(\d{3})\)? *-? *(\d{3}) *-? *(\d{4})" groups="areaCode prefix lineNumber"/>
    <test var="areaCode" ne="900"/>
  </rule>
  <rule name="local">
    <match var="number" pattern="(\d{3}) *-? *(\d{4})" groups="prefix lineNumber"/>
    <test var="prefix" ne="555"/>
  </rule>
</namespace>
```

Suppose we want to combine these rules into a single rule that matches both kinds of numbers, and applies the appropriate filter depending on what kind of number it is.

This does not work:

```xml
<rule name="both">
  <any>
    <match var="number" pattern="\(?(\d{3})\)? *-? *(\d{3}) *-? *(\d{4})" 
         groups="areaCode prefix lineNumber"/>
    <test var="areaCode" ne="900"/>
    <match var="number" pattern="(\d{3}) *-? *(\d{4})" 
         groups="prefix lineNumber"/>
    <test var="prefix" ne="555"/>
  </any>
</rule>
```

When we run this rule, each sub-expression generates solutions for the `any` block. That means if the first match succeeds, the rule will generate a solution--before testing the match. In the original example the testing was carried out because the match and test were surrounded by a rule, which contains an implicit `all` boolean expression.

But there are two solutions that will work, even without using anonymous local blocks. The first is to introduce a second rule which invokes the previous rules:

```xml
<namespace name="phone">
  <rule name="longDistance">
    <match var="number" pattern="\(?(\d{3})\)? *-? *(\d{3}) *-? *(\d{4})" 
       groups="areaCode prefix lineNumber"/>
    <test var="areaCode" ne="900"/>
  </rule>
  <rule name="local">
    <match var="number" pattern="(\d{3}) *-? *(\d{4})" 
       groups="prefix lineNumber"/>
    <test var="prefix" ne="555"/>
  </rule>
  <rule name="both">
    <any>
      <invoke rule="phone.longDistance"/>
      <invoke rule="phone.local"/>
    </any>
  </rule>
</namespace>
```

There's nothing wrong with doing it this way, and in fact it may be the best option in some situation.

We can also just wrap each match/test clause in an explicit `all` block:

```xml
<rule name="both">
  <any>
    <all>
      <match var="number" pattern="\(?(\d{3})\)? *-? *(\d{3}) *-? *(\d{4})" 
           groups="areaCode prefix lineNumber"/>
      <test var="areaCode" ne="900"/>
    </all>
    <all>
      <match var="number" pattern="(\d{3}) *-? *(\d{4})" 
             groups="prefix lineNumber"/>
      <test var="prefix" ne="555"/>
    </all>
  </any>
</rule>
```

This has the desired behavior. If the phone number has an area code and the first match succeeds, then the `all` block surrounding it will not generate a solution for the `any` block unless the test also succeeds. If the phone number doesn't have an area code, the next `all` block will generate a solution for it, as long as it passes the "555" test also enclosed in that `all` block.

But there's an even more concise and readable way to express this, which is based on the fact that Ladder treats `match`, and many other expressions, as a local block. That means it can contain sub-expressions, all of which are given the solution produced by the match before the match generates a solution for the rule or other expression that contains it. Because of that, we can rewrite the above as:

```xml
<rule name="both">
  <any>
    <match var="number" pattern="\(?(\d{3})\)? *-? *(\d{3}) *-? *(\d{4})" groups="areaCode prefix lineNumber">
      <test var="areaCode" ne="900"/>
    </match>
    <match var="number" pattern="(\d{3}) *-? *(\d{4})" groups="prefix lineNumber">
      <test var="prefix" ne="555"/>
    </match>
  </any>
</rule>
```

## Block-level modifiers

Anonymous local blocks can save us a couple lines of code. So? What's the big deal about that? There is none. The big deal about anonymous local blocks is their other capability--they can be used to apply _block level modifiers_. Block-level modifiers perform many useful filtering and modification of solutions that are difficult or impossible to perform using matches, binding, and tests.

### Count

Suppose you want to read the lines from a file using `lines`, but skip the first line. This can be accomplished using the block level modifier count, which sets a variable called "n" to an ordinal count of solutions produced by lines, and a clause that filters based on the value of n:

```xml
<rule name="main">
  <lines var="line" file="log.csv" count="n"/>
  <test var="n" gt="1"/>
</rule>
```

If log.csv contains this:

```
datetime,temp,notes
"2013-12-22T10:23:42Z",40.1,
"2013-12-22T10:23:43Z",40.0,
"2013-12-22T10:23:44Z",39.8,
"2013-12-22T10:23:45Z",-999,instrument failure
"2013-12-22T10:23:47Z",40.3,
```

then the above rule will generate the following solutions:

```
Solution 1 {
line: ""2013-12-22T10:23:42Z",40.1," 
   n: "2" 
}
Solution 2 {
line: ""2013-12-22T10:23:43Z",40.0," 
   n: "3" 
}
Solution 3 {
line: ""2013-12-22T10:23:44Z",39.8," 
   n: "4" 
}
Solution 4 {
line: ""2013-12-22T10:23:45Z",-999,instrument failure" 
   n: "5" 
}
Solution 5 {
line: ""2013-12-22T10:23:47Z",40.3," 
   n: "6" 
}
```

What if we just want the third line, whatever it is? Instead of using `count`and `test`, we can use the block-level modifier `nth`, and specify line 3. It will not produce any extra binding for the line number like `count` does:

```xml
<rule name="main">
  <lines var="line" file="log.csv" nth="3"/>
</rule>
```

which will generate a single solution:

```
Solution 1 {'line': '"2013-12-22T10:23:43Z",40.0,'}
```

### Distinct

But block-level modifiers are much more powerful than just counting. Suppose I have a file called "ids.csv" with the following data, but instead of looking at each occurrence we just want to know which species have been IDed in it:

```
ts,id
2014-09-15T13:24:06+0000,dogfish
2014-09-15T13:24:06+0000,skate
2014-09-15T13:24:08+0000,skate
2014-09-15T13:24:10+0000,skate
2014-09-15T13:24:11+0000,skate
2014-09-15T13:24:11+0000,blenny
2014-09-15T13:24:13+0000,monkfish
2014-09-15T13:24:13+0000,dogfish
2014-09-15T13:24:13+0000,monkfish
2014-09-15T13:24:13+0000,dogfish
2014-09-15T13:24:14+0000,dogfish
2014-09-15T13:24:14+0000,dogfish
2014-09-15T13:24:14+0000,blenny
```

We can do this simply with the `distinct` block-level modifier. distinct causes a block to throw away all variables in each solution it generates except those listed in the `distinct` attribute, and to return only one solution for each unique combination of those values:

```xml
<rule name="main">
  <csv file="ids.csv" distinct="id"/>
</rule>
```

which produces the following solutions:

```
Solution 1 {'id': 'dogfish'}
Solution 2 {'id': 'skate'}
Solution 3 {'id': 'blenny'}
Solution 4 {'id': 'monkfish'}
```

In this case there is only one variable being considered, but `distinct` can handle any number of variables. Suppose we have this input data:

```
ts,id,state
2014-09-15T13:24:06+0000,dogfish,live
2014-09-15T13:24:06+0000,skate,live
2014-09-15T13:24:08+0000,skate,dead
2014-09-15T13:24:10+0000,skate,live
2014-09-15T13:24:11+0000,skate,live
2014-09-15T13:24:11+0000,blenny,live
2014-09-15T13:24:13+0000,monkfish,dead
2014-09-15T13:24:13+0000,dogfish,live
2014-09-15T13:24:13+0000,monkfish,live
2014-09-15T13:24:13+0000,dogfish,live
2014-09-15T13:24:14+0000,dogfish,live
2014-09-15T13:24:14+0000,dogfish,live
2014-09-15T13:24:14+0000,blenny,dead
```

and this rule:

```xml
<rule name="main">
  <csv file="ids.csv" distinct="id state"/>
</rule>
```

We'll get these solutions:

```
Solution 1 {
   id: "dogfish" 
state: "live" 
}
Solution 2 {
   id: "skate" 
state: "live" 
}
Solution 3 {
   id: "skate" 
state: "dead" 
}
Solution 4 {
   id: "blenny" 
state: "live" 
}
Solution 5 {
   id: "monkfish" 
state: "dead" 
}
Solution 6 {
   id: "monkfish" 
state: "live" 
}
Solution 7 {
   id: "blenny" 
state: "dead" 
}
```

### Rename and as

Short variable names are useful, but sometimes a block generates solutions that shadow variables you want to retain. For example if we invoke the `r.person_friends` rule from this script:

```xml
<namespace name="r">
  <rule name="person">
    <vars names="name number">Jenny 867-5309</vars>
  </rule>
  <rule name="friends">
    <vars names="name number" delim=",">
      <vals>James Bond,007</vals>
      <vals>Blink,182</vals>
    </vars>
  </rule>
  <rule name="person_friends">
    <invoke rule="r.person"/>
    <invoke rule="r.friends"/>
  </rule>
</namespace>
```

we get the following solutions:

```
Solution 1 {
  name: "James Bond"
number: "007"
}
Solution 2 {
  name: "Blink"
number: "182"
}
```

It's possible to stash the existing value of person in a temporary variable, but this is inconvenient:

```xml
<namespace name="r">
  <rule name="person">
    <vars names="name number">Jenny 867-5309</vars>
  </rule>
  <rule name="friends">
    <vars names="name number" delim=",">
      <vals>James Bond,007</vals>
      <vals>Blink,182</vals>
    </vars>
  </rule>
  <rule name="person_friends">
    <invoke rule="r.person"/>
    <var name="person_name">${name}</var>
    <var name="person_number">${number}</var>
    <invoke rule="r.friends"/>
  </rule>
</namespace>
```

which gives these solutions:

```
Solution 1 {
         name: "James Bond"
       number: "007"
  person_name: "Jenny"
person_number: "867-5309"
}
Solution 2 {
         name: "Blink"
       number: "182"
  person_name: "Jenny"
person_number: "867-5309"
}
```

But it's more convenient to use the `rename` and `as` block-level modifiers, to accomplish the same objective:

```xml
<namespace name="r">
  <rule name="person">
    <vars names="name number">Jenny 867-5309</vars>
  </rule>
  <rule name="friends">
    <vars names="name number" delim=",">
      <vals>James Bond,007</vals>
      <vals>Blink,182</vals>
    </vars>
  </rule>
  <rule name="person_friends">
    <invoke rule="r.person"/>
    <invoke rule="r.friends" rename="name number"
                             as="friend_name friend_number"/>
  </rule>
</namespace>
```

which generates:

```
Solution 1 {
  friend_name: "James Bond"
friend_number: "007"
         name: "Jenny"
       number: "867-5309"
}
Solution 2 {
  friend_name: "Blink"
friend_number: "182"
         name: "Jenny"
       number: "867-5309"
}
```

`rename` and `as` can rename one or more solution variables, just separate them with spaces as in the examples above.

### Include and exclude

FIXME add this section