# Set Operations -CRUD

## Create a Set

### 1. Using Curly Braces {}
a. Empty set

```python
s1={}
print(type(s1))          # Output: <class 'dict'>

s1=set() 
print(type(s1))          # Output: <class 'set'>
```
b. tuple with items

```python
fruits={"apple","banana","mango"}  # set of Strings

numbers={1,2,3,4}                #set of numbers

mixed={"apple",1,False,67.83}    #set with mixed data type
```

### 2. Using set() function

a. Empty List

```python
s1=set()
```
b. From a tuple

```python
s1=set((1,2,3,4,5))
# output : {1,2,4,3,5}
```
c. From a String

```python
s1=set("hello")
# output : {'h','e','l','l','o'} (order may change)
```
d. From a range

```python
s1=set(range(1,8))         # start at 1(included) and end at 7(not include 8)
# output : {1,2,3,4,5,6,7}
```

## Access a Set

### 1. Check if an item exists

```python
s1 = {"apple","banana","cherry"}
if "banana" in s1:
  print("Yes")
# Yes
```
### 2. Iterate through the set (looping) 

```python
s1 = {"apple","banana","cherry"}
for x in s1:
 print(x)
# Output: 
# cherry
# apple
# banana
```
### 3. Retrieve and remove an arbitrary element 

```python
s1 = {"apple","banana","cherry"}
item=s1.pop()
print(item)    #randomly popped one element  eg. 'banana'
print(s1)      # {'cherry', 'apple'}
```
### 4.Convert the set to a list

```python
s1 = {"apple","banana","cherry"}
l1=list(s1)
print(l1[0])
```
## Update a Set

### 1. Add a single element 
```python
s1 = {"apple", "banana"}
s1.add("cherry")
print(s1)
# Output: {'apple', 'banana', 'cherry'} (order may vary)

```
### 2. Add multiple elements (Union) 

* Using the update() method:

```python
s1 = {"apple", "banana"}
l1t = ["kiwi", "orange"]
s2 = {"grape", "apple"}
s1.update(l1, s2)
print(s1)
# Output: {'apple', 'banana', 'kiwi', 'orange', 'grape'}
```
* Using the | (union) operator:

```python
s1 = {"apple", "banana"}
l1t = ["kiwi", "orange"]
s2 = {"grape", "apple"}
s3=s1 | l1| s2
print(s3)
# Output: {'apple', 'banana', 'kiwi', 'orange', 'grape'}
```

## Delete a Set

### 1. Deleting Specific Items from a Set

* remove(item): Removes the specified item. If the item is not found, it raises a KeyError.

```python
s1={"apple","banana","cherry"}
s1.remove("apple")
print(s1)
# Output: {'cherry','banana'}
s1.remove("grapes")  
print(s1)     # raise error
```
* discard(item): Removes the specified item if it is present. It does nothing and raises no error if the item is not found, making it a safer option.

```python
s1={"apple","banana","cherry"}
s1.discard("apple")
print(s1)
# Output: {'cherry','banana'}
s1.remove("grapes")  
print(s1)     # no error raised
```

* pop(): Removes and returns an arbitrary item from the set. Since sets are unordered, you do not know which item will be removed
```python
s1={"apple","banana","cherry"}
s2=s1.pop()      # randomly popped the element
print(s1)              # Output: {'cherry','banana'}
print(s2)              # 'apple'

```
### 2. Deleting All Items or the Entire Set 

* clear(): Removes all elements from the set, leaving the set object itself as an empty set set().

```python
s1= {"apple","banana","cherry"}
s1.clear()
print(s1)
# output : set()
```
* del keyword: Deletes the set object completely from the namespace. Trying to use the set name afterward will result in a NameError.

```python
s1= {"apple","banana","cherry"}
del s1
print(s1)
# This would raise a NameError
```

