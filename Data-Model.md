This document details how different types of datas and objects are represented in WendyVM memory.

## Primitives
Primitives such as Strings, Numbers, Booleans, `none` are stored as a single token in the memory. 

## Range
A range object is also stored as a single token with the type `RANGE`. The bounds of the range object is actually stored in the string component of the token data, two numbers separated by a `|`, in this format: `%d|%d`. Methods to extract each component can be found in [token.c](https://github.com/fg123/wendy/blob/master/src/token.c#L61).

## List
A list object is a reference to a `LIST_HEADER` object, after which are the actual contents of the list. The list header stores the length of the list. Suppose we had this code:
```
let a = [10, 20, 30]
```
The call stack would have the mapping `a -> 5`, where the LIST object is stored at address 5. This is an example of how the memory could look:
```
ADDRESS     TOKEN_TYPE      DATA
================================
...
5           LIST            8       <- points to LIST_HEADER
...         
8           LIST_HEADER     3       <- size of list
9           NUMBER          10
10          NUMBER          20
11          NUMBER          30
...
```
This means that retrieving the size of a list can be done in constant time, and lists are always passed by reference.