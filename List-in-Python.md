# List Operations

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
c.Nested List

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
c.From a String

```python
l1=list("hello")
# output : ['h','e','l','l','o']
```
d. From a range

```python
l1=list(range(1,8))         # start at 1(included) and end at 7(not include 8)
# output : [1,2,3,4,5,6,7]
```
### 3.Using List Comprehension

```python
#create a list of fruits containing the 'a'
fruits=["apple","banana","kiwi","mango","pine"]
l1=[x for x in fruits if "a" in x]
# output: ["apple","banana","mango"]
```
### 4.create a list with Repeated Elements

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