## Invoking a rule

Once you've located and parsed your Ladder file(s), each rule is associated with a Python function that can be dereferenced off of the `Resolver` instance. For example if I have the following Ladder file, `hgte.xml`:

```xml
<namespace name="myrules">
  <rule name="people">
    <var name="person">
      <val>Hansel</val>
      <val>Gretel</val>
      <val>Ted</val>
      <val>Alice</val>
    </var>
  </rule>
  <rule name="greetpeople">
    <invoke rule="myrules.people"/>
    <var name="greeting">Hello, ${person}.</var>
  </rule>
</namespace>
```

I can invoke `myrules.greetpeople` like this:

```python
from ladder import Resolver

r = Resolver('hgte.xml')

r.myrules.greetpeople()
```

The above invocation doesn't actually do anything with the solutions; to do that, iterate over them. Each solution is a dict:

```python
for s in r.myrules.greetpeople():
    print s['greeting']
```

will produce:

```
Hello, Hansel.
Hello, Gretel.
Hello, Ted.
Hello, Alice.
```

## Passing data to a rule

Data is passed to rules in bindings, that the rule can reference the same ways it refers to bindings it creates. Bindings are passed to rules as keyword arguments. For example, if I have the following Ladder script:

```xml
<rule name="main">
  <first>
    <test var="a" lt="${b}">
      <var name="message">${a} is less than ${b}</var>
    </test>
    <var name="message">${a} is greater than or equal to ${b}</var>
  </first>
</rule>
```

and I invoke it like this:

```python
r.main(a=3,b=5)
```

It will produce a single solution binding `message` to `3 is less than 5`.