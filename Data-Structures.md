# Lists

```
l = [1, 2, 3] 
```

# Tuples

The main difference being that tuple manipulation is faster than the list because tuples are immutable.

```
l = (1, 2, 3)
```

# Dicts

A dictionary is a sequence of items. Each item is a pair made of a key and a value. Dictionaries are not sorted. You can access the list of keys or values independently.

```
dict1 = {'color': 'blue', 'shape': 'square', 'volume':40}
```

# Strings

Single and double quotes are special characters. There are used to defined strings. There are actually 3 ways to define a string using either single, double, or triple quotes:

```
text = 'The surface of the circle is 2 pi R = '
text = "The surface of the circle is 2 pi R = "
text = '''The surface of the circle is 2 pi R = '''
```

# Sets

Sets are constructed from a sequence (or some other iterable object). Since sets cannot have duplicated, there are usually used to build a sequence of unique items (e.g., set of identifiers).

```
>>> a = set([1, 2, 3, 4])
>>> b = set([3, 4, 5, 6])
>>> a | b # Union
{1, 2, 3, 4, 5, 6}
>>> a & b # Intersection
{3, 4}
>>> a < b # Subset
False
>>> a - b # Difference
{1, 2}
>>> a ^ b # Symmetric Difference
{1, 2, 5, 6}
```


# Frozensets

Sets are mutable, and may therefore not be used, for example, as keys in dictionaries.

Another problem is that sets themselves may only contain immutable (hash table) values, and thus may not contain other sets.

Because sets of sets often occur in practice, there are the frozenset type, which represents immutable (and, therefore, hashable) sets.

```
>>> a = frozenset([1, 2, 3])
>>> b = frozenset([2, 3, 4])
>>> a.union(b)
frozenset([1, 2, 3, 4])
```
