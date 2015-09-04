What is Ladder?
Ladder, previously known as the Local Data Resolver, is a language for enabling consistent identification of and access to data objects even when they:

1. are embedded in ad hoc or underdocumented text file formats (e.g., filename patterns, URL patterns, CSV columns)
1. are not in consistent locations in a filesystem (e.g., split across several different directories or servers, each of which has a slightly different directory layout and file naming convention)

Ladder is not a database or repository, and unlike a database or repository does not require that data be reformatted, uploaded, or restructured in order for it to work. Rather, it can provide easier and more consistent access to existing data in existing filesystem (or WWW) locations. However, there are some capabilities of databases and repositories (especially databases) that it lacks, and so it should not be considered a substitute for those technologies; notably, Ladder cannot:

1. perform complex spatiotemporal queries across data in filesystems (this is best done by uploading metadata to a database supporting those operations)
1. extract information from arbitrary binary file formats (no generalized solution has been found for this problem despite efforts such as DFDL)
1. do any kind of arithmetic beyond simple inequalities
1. perform analysis or other computational work

So what is Ladder? It is a language for specifying rules about strings and files, and searching for patterns that satisfy those rules. When these rules are invoked, they can

1. convert a string into a set of variables
1. generate candidate "solutions" by substituting variable values into templates
1. filter candidate solutions based on tests and boolean expressions
1. test templates against the filesystem to see if a candidate pathname exists
1. read lines from a file or URL and apply rules to them

## How can I use Ladder?

Ladder is defined as an XML language. Ladder files contain one or more rules. After parsing the XML file, a rule can be invoked as a Python function, passing text data in and receiving zero or more solutions produced by applying the rule to input data.

Ladder can also be used on the command line, but this is mostly for debugging purposes.