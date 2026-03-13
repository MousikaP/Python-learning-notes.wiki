# Operation in Dictionary - CRUD

## Create a Dictionary

### 1. Using Curly Braces {} 

    **Syntax: dictionary_name = {key1: value1, key2: value2}**      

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
## Update a dictionary

### 1. Using Direct Assignment ([] =)

* To modify an existing value

```python

d1 = {'a': 1, 'b': 2}
d1['a'] = 100  # Updates the value for key 'a'
print(d1)
# Output: {'a': 100, 'b': 2}
```
* To add a new key-value pair

```python
d1 = {'a': 1, 'b': 2}
d1['c'] = 3    # Adds a new key-value pair
print(d1)
# Output: {'a': 1, 'b': 2, 'c': 3}
```

### 2. Using the update() Method

a. Update with another dictionary
```python
d1 = {'a': 1, 'b': 2}
d2 = {'b': 5, 'c': 7}
d1.update(d2)
print(d1)
# Output: {'a': 1, 'b': 5, 'c': 7}
```
b. Update with an iterable (list of tuples)
```python
d1 = {'x': 10}
d1.update([('y', 20), ('z', 30)])
print(d1)
# Output: {'x': 10, 'y': 20, 'z': 30}
```
c. Update using keyword arguments
```python
d1 = {'p': 1}
d1.update(q=2, r=3)
print(d1)
# Output: {'p': 1, 'q': 2, 'r': 3}
```
### 3. Using the Merge Operator
```python
d1 = {'a': 1, 'b': 2}
d2 = {'b': 5, 'c': 7}
d3 = dict1 | dict2
print(d3)
# Output: {'a': 1, 'b': 5, 'c': 7}
print(d1)
# Output: {'a': 1, 'b': 2} (original dictionary is unchanged)
```

## Delete a Dictionary

### 1. Delete a specific key-value pair 

* del keyword: This is the most common and efficient way to remove a key when you don't need its value returned.

```python
my_dict = {"brand": "Ford", "model": "Mustang", "year": 1964}
del my_dict["model"]
# my_dict is now: {"brand": "Ford", "year": 1964}
```
* pop() method

```python
d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}
removed_value = d1.pop("model")
# removed_value is: "Mustang"
# d1 is now: {"brand": "Ford", "year": 1964}
```

* popitem() method : This method removes and returns the last inserted key-value pair as a tuple
```python
d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}
removed_item = d1.popitem()
# removed_item is: ("year", 1964)
# d1 is now: {"brand": "Ford", "model": "Mustang"}
```
### 2. Clear all items from a dictionary

```python

d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}
d1.clear()
# d1 is now: {}
```
### 3. Delete the entire dictionary object 

```python
d1 = {"brand": "Ford", "model": "Mustang", "year": 1964}
del d1
# Attempting to use d1 after this point will result in a NameError
```