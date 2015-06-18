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

<br>
<br>
<br>

### designing templates

Now that you've got a handle on the technical aspect of templates, it's time to turn our attention to the more artistic aspect, i.e. the difficult part.

Finding a perfect directory layout can be difficult as it depends heavily on how you intend on using it, and sometimes it can take time to fully understand the content you design for. Here are a few key factors to consider during your deliberations.

[[https://cloud.githubusercontent.com/assets/2152766/8225531/e0b6859a-158d-11e5-9fe7-844f9e0facf7.png|width=400px]]

Each factor provides benefits whilst taking other benefits away. Here are a few extremes to bring the point home.

[[https://cloud.githubusercontent.com/assets/2152766/8225580/5c977c0a-158e-11e5-9a66-916f0b26b085.png|width=400px]]

[1]: https://docs.python.org/2/library/string.html#formatstrings