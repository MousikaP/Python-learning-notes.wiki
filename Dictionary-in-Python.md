# Operation in Dictionary - CRUD

## Create a Dictionary

### 1. Using Curly Braces {} 

    **Syntax: dictionary_name = {key1: value1, key2: value2} **       

a. Empty dictionary {}

```python
d1={}
```

b. Dictionary with items

```python
person = {
    "name": "Alice",
    "age": 30,
    "role": "Engineer"
}
print(person)
# Output: {'name': 'Alice', 'age': 30, 'role': 'Engineer'}
```
### 2. Using the dict() Constructor

a. From keyword arguments:

```python
student = dict(name="Alice", grade="A", age=22)
print(student)
# Output: {'name': 'Alice', 'grade': 'A', 'age': 22}
```
b. From a list of tuples:

```python
data_pairs = [("name", "Bob"), ("age", 25), ("city", "Los Angeles")]
person_dict = dict(data_pairs)
print(person_dict)
# Output: {'name': 'Bob', 'age': 25, 'city': 'Los Angeles'}
```

c. From two lists using zip():

```python
keys = ["name", "age", "role"]
values = ["Bea", 28, "Manager"]
d1= dict(zip(keys, values))
print(d1)
# Output: {'name': 'Bea', 'age': 28, 'role': 'Manager'}
```

### 3. Using Dictionary Comprehension

**Syntax: {key: value for item in iterable}**

```python
squares = {x: x*x for x in range(1, 6)}
print(squares)
# Output: {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```
## Access a Dictionary

### 1. Accessing Individual Values

* Using square brackets []: This is the most direct method. If the key is not found, it will raise a KeyError.

```python
d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}
print(d1["brand"])
# Output: Ford
```
* Using the .get() method: This method is safer as it returns None (or a specified default value) if the key is not found, instead of raising an error.

```python
d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}
print(d1.get("model")        # Output: Mustang

print(d1.get("color"))      # Output : None

print(d1.get("color","Not available"))   # Output : Not available

```

### 2. Accessing All Keys, Values, or Items

* .keys(): Returns a view of all keys in the dictionary.

```python
d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}
keys = d1.keys()
print(keys)
# Output: dict_keys(['brand', 'model', 'year'])
```
* .values(): Returns a view of all values in the dictionary.

```python
d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}
values= d1.values()
# Output: dict_values(['Ford', 'Mustang', 1964])
```

* .items(): Returns a view of all key-value pairs as a list of tuples (e.g., ('key', 'value')).

```python
d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}
items=d1.items()
print(items)
# Output: dict_items([('brand', 'Ford'), ('model', 'Mustang'), ('year', 1964)])
```

### 3. Iterating Through a Dictionary

```python
d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}

for key in d1:
  print(key) # This prints only the keys

for value in d1.values():
  print(value) # This prints only the values

# To access both keys and values simultaneously (recommended)
for key, value in d1.items():
  print(f"{key}: {value}")
```