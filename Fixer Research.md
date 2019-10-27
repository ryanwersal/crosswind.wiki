# Research/Notes

Notes for figuring out what this is, means, and how we make more of it:

```python
PATTERN = """
  power< 'os' trailer< dot='.' name='getcwd' > any* >
  |
  import_from< 'from' 'os' 'import' bad='getcwd' >
"""
```

Documentation/Resource links:

- <https://docs.python.org/3/library/2to3.html>
- <http://python3porting.com/bookindex.html>
- <https://portingguide.readthedocs.io/en/latest/>
- <http://svn.python.org/projects/sandbox/trunk/2to3/scripts/find_pattern.py>
