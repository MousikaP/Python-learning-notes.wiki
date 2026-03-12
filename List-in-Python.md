# List Operations -CRUD

## Create a List

### 1. Using square bracket []

a. Empty list

```python
l1=[]
```
b. List with items

```python
fruits=["apple","banana","mango"]  # List of Strings

numbers=[1,2,3,4]                 #list of numbers

mixed=["apple",1,False,67.83]     #List with mixed data type
```
c. Nested List

```python
l1=[[1,2,3],[4,5,6],[7,8,9]]
```

### 2. Using list() function

a. Empty List

```python
l1=list()
```
b. From a tuple

```python
l1=list((1,2,3,4,5))
# output : [1,2,3,4,5]
```
c. From a String

```python
l1=list("hello")
# output : ['h','e','l','l','o']
```
d. From a range

```python
l1=list(range(1,8))         # start at 1(included) and end at 7(not include 8)
# output : [1,2,3,4,5,6,7]
```
### 3. Using List Comprehension

```python
#create a list of fruits containing the 'a'
fruits=["apple","banana","kiwi","mango","pine"]
l1=[x for x in fruits if "a" in x]
# output: ["apple","banana","mango"]
```
### 4. create a list with Repeated Elements

```python
l1=[5,3,1]*3
# output: [5,3,1,5,3,1,5,3,1]
```

## Access a List

### 1. Accessing Individual Elements

a. Positive Indexing

```py
l1=["apple","banana","gova"]
print(l1[0])   # output : apple
print(l1[1])    # output : banana
print(l1.[5])   # IndexError: list index out of range
```
b. Negative Indexing

```py
l1=["apple","banana","gova"]
print(l1[-1])   # output : gova
print(l1[-2])    # output : banana
```

### 2. Accessing a Range of Elements (Slicing)

```python
l1=["apple","banana","gova","cherry","pine"]
print(l1[1:4])             # output : ['banana','gova','cherry']

print(l1[2:])              # output : ['gova','cherry','pine']

print(l1[:3]               # output : ['apple','banana','gova']

# using a step of 2
print(l1[::2])             # output : ['apple','gova','pine']

print(l1[-3:-1])           # output : ['gova', 'cherry']

print(l1[-1:-3])           # output : []
```

### 3. Iterating Through List

a. Iterating by value:

```python
fruits = ["apple", "banana" , "mango"]
for v in fruits:
    print(v)
```
b. Iterating with index and value:
 
```python
fruits = ["apple", "banana" , "mango"]
for i,v in enumerate(fruits):
  print(f"Index : {i} - Value : {v})
```

### 4. Acessing Element in Nested List

```python
l1=[[1,2,3],[4,5,6],[7,8,9]]

print(l1[1][2])    # output : 6
```

## Update a List

### 1. Change a Single Element

```python
l1= ["apple", "banana" , "mango"]

# change the second item (index 1)
l1[1]="gova"
print(l1)
# output: ['apple','gova','mango']
```
### 2. Adding Items

a. append() : Adds a Single item to the end of the list.

```python 
l1= ["apple", "banana" , "mango"]
l1.append("orange")
print(l1)
# output : ['apple', 'banana' , 'mango', 'orange']   
```
b. insert() : Inserts an item at a specified index.

```python
l1= ["apple", "banana" , "mango"]
l1.insert(1,"orange")
print(l1)
# output : ['apple', 'orange', 'banana' , 'mango'] 
```
c. extend() : Adds the elements of another iterable (list, tuple, etc.) to the end of the current list.

```python
l1=["apple","banana"]
l2=("mango","gova")
l1.extend(l2)
print(l1)
# output : ['apple', 'banana', 'mango', 'gova']
```
### 3. Changing Multiple Elements (Slicing)

```python
l1 = [10, 20, 30, 40, 50]
# Replace elements at indices 1, 2, and 3 with new values
l1[1:4] = [21, 31, 41]
print(l1)
# Output: [10, 21, 31, 41, 50]
```
### 4. Modifying Elements with a Loop or List Comprehension 

a. Using enumerate() in a loop to modify in-place:

```python
l1 = [1, 2, 3, 4]
for i, v in enumerate(l1):
    if v % 2 == 0:
        l1[i] = v * 2
print(l1)
# Output: [1, 4, 3, 8]
```
b. Using a list comprehension to create a new list:

```python
l1 = [1, 2, 3, 4]
l2 = [x * 2 if x % 2 == 0 else x for x in my_list]
print(l2)
# Output: [1, 4, 3, 8]
```

### 5. Sorting and Reversing

a. sort() : Sorts the list in place.

```python
l1= [4, 2, 6, 5, 1, 3]
l1.sort()
print(l1)
# Output: [1, 2, 3, 4, 5, 6]
```
b. reverse(): Reverses the elements of the list in place.
```python
l1=[1,2,3,4,5]
l1.reverse()
print(l1)
# Output: [5, 4, 3, 2, 1]
```
## Delete a list

### 1. Removing Specific Items

a. By Value: Use the remove() method to remove the first occurrence of a specified value.
    
```python
l1 = ['apple', 'banana', 'cherry', 'apple']
l1.remove('apple')
print(l1)
# Output: ['banana', 'cherry', 'apple']
```
**if the value is not found**

```python
l1 = ['apple', 'banana', 'cherry', 'apple']
l1.remove('apple')
print(l1)
#ValueError: list.remove(x): x not in list
```
b. By Index : Use the del statement or the pop() method with the item's index

* del statement: Removes the item at a specific index without returning it.

```python
l1 = ['apple', 'banana', 'cherry']
del l1[1]
print(l1)
# Output: ['apple','cherry']
```
* pop() method: with index

```python
l1 = ['apple', 'banana', 'cherry']
removed_item=l1.pop(1)
print(l1)                      # Output: ['apple', 'cherry']
print(removed_item)            # Output : banana
```
* pop() method: with out index

```python
l1 = ['apple', 'banana', 'cherry']
removed_item=l1.pop()
print(l1)                      # Output: ['apple', 'banana']
print(removed_item)            # Output : cherry
```
### 2. Removing Multiple Items

a. By Index Range: Use the del statement with slice notation to remove a range of elements.

```python
l1 = ['a', 'b', 'c', 'd', 'e']
del l1[1:4]                      # removes elements at index 1, 2, and 3
print(l1)
# Output: ['a', 'e']
```
b. Based on a Condition: Use a list comprehension to create a new list that excludes items based on a condition. 

```python
l1 = [1, 2, 3, 4, 5, 6]
# Create a new list with only odd numbers (excluding even)
l2 = [x for x in my_list if x % 2 != 0]
print(l2)
# Output: [1, 3, 5]
```
### 3. Clearing or Deleting the Entire List

a. Clear all elements (keep the list object): 

```python
l1=[1,2,3,4]
l1.clear()
print(l1)
# Output: [] 
```
**By using del with slicing --> will give empty list**
```python
l1=[1,2,3,4]
del l1[:]
print(l1)
# Output: [] 
```
b. Delete the entire list object (remove the variable name): 

```python
l1 = [1, 2, 3, 4]
del l1
print(l1)
# This would raise a NameError
```
