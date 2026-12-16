# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program

```python
dictionary = {'b': 'apple', 'a': 'orange', 'c': 'banana'}
print('Original:', dictionary)
print('Sorted by keys:', dict(sorted(dictionary.items())))
print('Sorted by values:', dict(sorted(dictionary.items(), key=lambda item: item[1])))
```

**Explanation:** The lambda selects the value from each pair.

## Sample Output

Expected sample output:
```text
Original: {'b': 'apple', 'a': 'orange', 'c': 'banana'}
Sorted by keys: {'a': 'orange', 'b': 'apple', 'c': 'banana'}
Sorted by values: {'b': 'apple', 'c': 'banana', 'a': 'orange'}
```

## Result

The program demonstrates the specified Python concept.
