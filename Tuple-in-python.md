# Tuple Operations -CRUD

## Create a Tuple

### 1. Using Parentheses ()

a. Empty Tuple

```python
t1=()
print(t1)
# Output : ()
```
b. Tuple with items 

```python

single_item=("apple",)           # The comma makes it a tuple

fruits=("apple","banana","mango")  # Tuple of Strings

numbers=1,2,3,4                 #tuple of numbers-without parentheses also a tuple

mixed=("apple",1,False,67.83)     #Tuple with mixed data type
```
c. Nested Tuple

```python
l1= 1,2,3,(4,5)        # Output : (1,2,3,(4,5))
```

### 2. Using tuple() function

a. Empty tuple

```python
l1=tuple()
```
b. From a list

```python
l1=tuple([1,2,3,4,5])
# output : (1,2,3,4,5)
```
c. From a String

```python
l1=tuple("hello")
# output : ('h','e','l','l','o')
```
d. From a dictionary (only keys are included)

```python
d1=tuple({"apple":1,"banana":2})
print(d1)                              # Output: ('apple', 'banana') 
```
e. From a range

```python
l1=tuple(range(1,8))         # start at 1(included) and end at 7(not include 8)
# output : (1,2,3,4,5,6,7)
```

## Access a Tuple

### 1. Accessing Individual Elements

a. Positive Indexing

```python
t1 =("apple","banana","gova")
print(t1[0])   # output : apple
print(t1[1])    # output : banana
print(t1[5])   # IndexError: list index out of range
```
b. Negative Indexing

```python
l1=("apple","banana","gova")
print(t1[-1])   # output : gova
print(t1[-2])    # output : banana
```

### 2. Accessing a Range of items (Slicing)

```python
t1=("apple","banana","gova","cherry","pine")
print(t1[1:4])             # output : ('banana','gova','cherry')

print(t1[2:])              # output : ('gova','cherry','pine')

print(t1[:3]               # output : ('apple','banana','gova')

# using a step of 2
print(t1[::2])             # output : ('apple','gova','pine')

print(t1[-3:-1])           # output : ('gova', 'cherry')

print(t1[-1:-3])           # output : []  --->[smaller : Larger]
```

### 3. Looping Through Tuple

a. Iterating by value:

```python
fruits = ("apple", "banana" , "mango")
for v in fruits:
    print(v)
```
b. Iterating with index and value:
 
```python
fruits = ("apple", "banana" , "mango")
for i,v in enumerate(fruits):
  print(f"Index : {i} - Value : {v}")
```
### 4. Unpacking a Tuple

```python
fruits = ("apple", "banana", "cherry")
(green, yellow, red) = fruits
print(green) # Output: apple
print(yellow) # Output: banana
print(red) # Output: cherry
```

### 5. Acessing Element in Nested List

```python
t1=(1,2,(3,4,5),6)

print(l1[2][0])    # output : 3
```

## Update a List

### 1. Change a Single Element 

**Convert the tuple to a list and back (Recommended for multiple changes)** 

```python
t1= ("apple", "banana" , "mango")
l1=[*t1]                                  # set to list conversion
# change the second item (index 1)
l1[1]="gova"
t1=tuple(y)
print(t1)
# output: ('apple','gova','mango')
```
### 2. Use concatenation to create a new tuple 

* To add items:

```python
t1 = ("apple", "banana", "cherry")
t2 = ("orange",)                    # Note the comma to define a single-element tuple
t1 += t2                      # Creates a new tuple and reassigns the variable
print(t1)
# Output: ('apple', 'banana', 'cherry', 'orange')
```
* To change a specific element using slicing:
```python
tup = (1, 2, 3, 4, 5)
print("Original tuple", tup)
# Create a new tuple with an updated value at index 2
tup = tup[:2] + (100,) + tup[3:]
print("Updated tuple", tup)
# Output: Original tuple (1, 2, 3, 4, 5)
# Output: Updated tuple (1, 2, 100, 4, 5)
```
3. Use tuple unpacking (for multiple simultaneous changes) 
```python
t = (10, 20, 30, 40)
# Unpack and assign to new variables, changing one value
a, b, c, d = t
b = 100
t = (a, b, c, d) # Create a new tuple
print(t)
# Output: (10, 100, 30, 40)
```

## Delete a list

### 1. Delete the Entire Tuple 
```python
t1=("apple","banana","cherry")
# Delete the entire tuple
del t1
print(t1)         # Trying to print the tuple after deletion will raise a NameError

```
### 2. Delete" a Specific Item (Workaround) 

```python
t1=("apple","banana","cherry")
l1=[*t1]
l1.remove("banana")
t1=tuple(l1)
print(t1)
# Output: ('apple', 'cherry')
```
### 3. Create a New Tuple Using Slicing or Comprehension 

a.Using Slicing

```python
t1=("apple","banana","cherry")
t2=t1[1:]
print(t2)
# Output: ('banana', 'cherry')
``` 
b. Using a Generator/List Comprehension (for specific values/conditions)
```python
t1 = (1, 5, 3, 6, 8, 3)
t2= tuple(x for x in t1 if x!=3)
print(t2)
# Output: (1, 5, 6, 8)
```
