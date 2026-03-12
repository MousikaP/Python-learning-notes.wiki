# List Operations

## Create a List

### 1. Using square bracket []

* Empty list

```python
l1=[]
```
* List with items

```python
fruits=["apple","banana","mango"]  # List of Strings

numbers=[1,2,3,4]                 #list of numbers

mixed=["apple",1,False,67.83]     #List with mixed data type
```
* Nested List

```python
l1=[[1,2,3],[4,5,6],[7,8,9]]
```

### 2. Using list() function

* Empty List

```python
l1=list()
```
* From a tuple

```python
l1=list((1,2,3,4,5))
# output : [1,2,3,4,5]
```
* From a String

```python
l1=list("hello")
# output : ['h','e','l','l','o']
```
* From a range

```python
l1=list(range(1,8))         # start at 1(included) and end at 7(not include 8)
# _output : [1,2,3,4,5,6,7]_
```