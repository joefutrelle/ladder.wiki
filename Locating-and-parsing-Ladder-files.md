To use Ladder in a Python application, you first need to parse your Ladder XML file(s) to create a `ladder.Resolver` object.

If you know the location of the one or more Ladder files you want to use, you can pass them as arguments to `Resolver`'s constructor:

```python
from ladder import Resolver

r = Resolver('file1.xml','file2.xml')
```

Another option is to place a resolver file on your Python path, and use the utility function `ladder.get_resolver` to parse it:

```python
from ladder import get_resolver

r = get_resolver('file.xml')
```

> Note: if you call `get_resolver` repeatedly, it will initially cache the parsed resolver and subsequently return the cached resolver, ignoring any changes that may have been made to the resolver's XML file