This page provides a soft introduction to the concept of templates, also known as parameter expansion.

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

<br>
<br>
<br>

### binding

The way templates are assigned to their corresponding item in the inventory is via their "binding".

![image](https://cloud.githubusercontent.com/assets/2152766/8279861/cac9c338-18cf-11e5-83ef-805a48b9faee.png)

<br>
<br>
<br>

### comparisons

Glance at some of the differences between templates created with other templating systems.

**An advertisement project**

```bash
└─ myproject
    └─ dev
        ├─ modeling
        │   └─ characters
        │       └─ ben
        └─ rigging
            └─ characters
                └─ ben
```

- [A: lucidity](https://gist.github.com/mottosso/e031a85d5d51c0f104c3)
- [[B: ada]]
- [C: be](https://gist.github.com/mottosso/1de35452c99f58df602e)

**A film project**

- [[A: lucidity]]
- [[B: ada]]
- [[C: be]]

**A game project**

- [[A: lucidity]]
- [[B: ada]]
- [[C: be]]
