## Rules

A Ladder program (or "script") is made out of rules. Each rule has a name. Ladder scripts are written in XML. Here is a simple ladder script with one rule that prints "Hello, world.":

```xml
<rule name="main">
  <log>Hello, world.</log>
</rule>
```

Printing things is not what Ladder is for, but the log statement provides that capability, which is useful for debugging and development. If this script was stored in a file called hello.xml, you could invoke this rule with the following command:

```
python ladder hello.xml main
```

which names the file, then the rule. You'll see this output:

```
Hello, world.
Solution 1 {}
```

Ladder has printed "Hello, world." and it has also generated a "solution". We'll learn more about solutions later. Normally, Ladder is not called from the command line, but we'll be using that a lot in this tutorial to simplify the examples and make it easy to understand how to run them.

> Note: if you're unfamiliar with XML, you may want to learn the basics, because this tutorial will not cover XML itself. A popular way to learn XML is the XML tutorial on w3schools.com

## Namespaces

As Ladder scripts grow more complex, they have more and more names in them. To prevent the confusion this might cause, you can organize a Ladder script (or set of Ladder scripts) into namespaces. In this example, we have placed the previous rule in a namespace called "hello":

```xml
<namespace name="hello">
  <rule name="main">
    <log>Hello, world.</log>
  </rule>
</namespace>
```

which changes the name of our rule to hello.main. So we'd run it like this:

```
python ladder hello.xml hello.main
```

and get the same results as before. Namespaces can nest arbitrarily deep, but there can only be one top-level namespace per file. Here's an example of several levels of namespace nesting:

```xml
<namespace name="greetings">
  <namespace name="hello">
    <rule name="main">
      <log>Hello, world.</log>
    </rule>
  </namespace>
  <namespace name="goodbye">
    <rule name="main">
      <log>Goodbye, world.</log>
    </rule>
  </namespace>
</namespace>
```

Now if you invoke greetings.hello.main Ladder will print "Hello, world." but if you invoke greetings.goodbye.main Ladder will print "Goodbye, world." We won't be using namespaces again until later in the tutorial. For now, just remember that every rule has a name, and that name is in some namespace (even if it's the top-level, anonymous namespace).

For more on namespaces, see [[Using multiple rules]].

## Variables 1

Variables are how Ladder keeps track of things that it has found or that it is looking for. Each variable has a name, but unlike rule names, variable names are not organized into namespaces (more on that later).

The simplest operation you can do on a variable is to set its value (also known as "binding" the variable's name to a value). In this rule we bind the variable "greeting" to "Hello, world.":

```xml
<rule name="hello">
  <var name="greeting">Hello, world.</var>
</rule>
```

invoking this rule from the command line does something we haven't seen before--it generates a non-empty solution:

```
Solution 1 {'greeting': 'Hello, world.'}
```

a solution is a set of variables, where each one has a name and a value (aka a "binding"). Binding a variable in a rule results in the rule generating at least one solution, unless you explicitly prevent the rule from generating that solution. If you set a variable twice, the second value "shadows", or replaces, the first. For instance this rule:

```xml
<rule name="hello">
  <var name="greeting">Hello, world.</var>
  <var name="greeting">Hi there, world.</var>
</rule>
```

generates this solution:

```
Solution 1 {'greeting': 'Hi there, world.'}
```

but if you set a variable with a different name, both variable bindings are returned as a single solution:

```xml
<rule name="hello">
  <var name="greeting">Hello, world.</var>
  <var name="bleating">Baaaaa</var>
</rule>
```

```
Solution 1 {
bleating: "Baaaaa" 
greeting: "Hello, world." 
}
```

> Note: when ladder prints out solutions, it puts quotation marks around the values of variables. Those quotation marks are just a visual aid and are not part of the variables' values.

For convenience, you can bind more than one variable at once with the vars statement. This script is equivalent to the previous one:

```xml
<rule name="hello">
  <vars names="greeting bleating" delim="/">Hello, world./Baaaaa</vars>
</rule>
```

Note that we had to specify a delimiter, because the default delimiter is a space which would split the string "Hello, world" in half.

## Interpolation 1

So what? Setting variables doesn't accomplish much for us. The real power of variables in Ladder comes from interpolation. Interpolation in this context means being able to include the value of a variable in another expression or piece of code simply by naming the variable. In Ladder this is done by enclosing the variable name in `${` and `}`. In this example, a variable is bound and then interpolated into the value of a second variable:

```xml
<rule name="main">
  <var name="person">Joe</var>
  <var name="greeting">Hello, ${person}.</var>
</rule>
```

with the results:

```
Solution 1 {
greeting: "Hello, Joe." 
  person: "Joe" 
}
```

Interpolation is at the core of almost every useful Ladder script, and we'll return to it soon to see some of its many applications.

## Variables 2

So far, we've only seen rules that generate a single solution. That's because we've only ever bound a variable once. But wait, didn't we bind a variable twice earlier and saw that it "shadowed" the previous value? How can we avoid this shadowing so that we can have the variable take on different values at different times? By using a solution generating block. The simplest solution generating block is a var statement with multiple values, which generates one solution per value. Here's an example:

```xml
<rule name="main">
  <var name="animal">
    <val>bear</val>
    <val>fox</val>
  </var>
</rule>
```

which generates two solutions, one for each value of "animal":

```
Solution 1 {'animal': 'bear'}
Solution 2 {'animal': 'fox'}
```

Remember how solutions are generated whenever there is nothing left to do in a rule? If we add another multiple-binding var block after the first one, it will run once for each solution generated by the previous one, meaning it will generate two solutions for each of the two solutions generated above it.

```xml
<rule name="main">
  <var name="animal">
    <val>bear</val>
    <val>fox</val>
  </var>
  <var name="habitat">
    <val>arctic</val>
    <val>temperate</val>
  </var>
</rule>
```

that results in four solutions:

```
Solution 1 {
 animal: "bear" 
habitat: "arctic" 
}
Solution 2 {
 animal: "bear" 
habitat: "temperate" 
}
Solution 3 {
 animal: "fox" 
habitat: "arctic" 
}
Solution 4 {
 animal: "fox" 
habitat: "temperate" 
}
```

Because this is a recursive, combinatorial process, it is possible to generate a large number of solutions with a small amount of code, so later we will cover some ways to prevent generating too many solutions too early in a script.

var is by no means the only kind of solution generating block in Ladder. For example, this script uses the path generator to list the contents of the /tmp directory:

```xml
<rule name="main">
  <path var="tmpfile" match="/tmp/*"/>
</rule>
```

which on my system right now generates the following solutions:

```
Solution 1 {'tmpfile': '/tmp/py6630Y_X'}
Solution 2 {'tmpfile': '/tmp/py25397SQU'}
Solution 3 {'tmpfile': '/tmp/py28159pZj'}
Solution 4 {'tmpfile': '/tmp/py25397faa'}
Solution 5 {'tmpfile': '/tmp/matplotlib-www-data'}
Solution 6 {'tmpfile': '/tmp/py22261qNE'}
Solution 7 {'tmpfile': '/tmp/py6630ezU'}
Solution 8 {'tmpfile': '/tmp/joboa_rsa.pub'}
Solution 9 {'tmpfile': '/tmp/py222614D1'}
Solution 10 {'tmpfile': '/tmp/py22261WJf'}
Solution 11 {'tmpfile': '/tmp/py28159ZYf'}
Solution 12 {'tmpfile': '/tmp/py6630L1R'}
Solution 13 {'tmpfile': '/tmp/py28159mil'}
Solution 14 {'tmpfile': '/tmp/py253979RP'}
```

We'll look at the path generator in more detail later.

Continue to [[Matching]].