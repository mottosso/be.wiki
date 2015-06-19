Templates are what you use to define a directory structure for items in your inventory.

<br>
<br>
<br>

### introduction

Modelled after the Python [format][1] syntax, templates provide a minimal yet flexible way of designing a fixed directory structure in a dynamic fashion.

```python
>>> template = "{a}/{b}/{c}"
>>> template.format(a="grandparent", b="parent", c="child")
grandparent/parent/child
```

From the documentation:

> Format strings contain “replacement fields” surrounded by curly braces {}. Anything that is not contained in braces is considered literal text, which is copied unchanged to the output. 

[1]: https://docs.python.org/2/library/string.html#formatstrings