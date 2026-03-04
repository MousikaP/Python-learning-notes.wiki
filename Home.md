
 ****EVERYTHING IS OBJECT IN PYTHON**** (Python is object oriented program)

DAY-1:(03.03.26)

1.Memory management in python:

#Stack -->stores variable references

#Heap -->stores actual objects

a=10

print(id(a))

140730786936008

b=50

print(id(a)

140730786936072

**--->variable in Python stores a reference to an object, not the actual value itself**

**--->Python is Dynamically typed Programing language**

     1.becoz language will decide what is the type of the variable depending on the value stored in it

     2.Everything in Python is the object.objects are created on the heap.Every object will have an address and the address is always stored in the reference.Reference is created on the stack 

Day-2:(04.03.26)

#learn from w3-school

**1.INTRODUCTION**

Guido van Rossum --February 20, 1991

High level Language

python comes under Procedural,object and functional oriented

Platform independent

**2.How Python works**

<img width="300" height="177" alt="image" src="https://github.com/user-attachments/assets/0d4c0dad-5fc2-492f-a268-d6d72b7215d5" />

**3.variables**

-->**Camel Case:** Each word, except the first, starts with a capital letter

eg: myVariableName = "John"

-->**Pascal Case:** Each word starts with a capital letter

eg: MyVariableName = "John"

-->**Snake Case:** Each word is separated by an underscore character

eg: my_variable_name = "John"

-->**Global variable**

Create a variable outside of a function, and use it inside the function

eg:

x = "awesome"

def myfunc():

             print("Python is " + x)

myfunc()

Output: Python is awesome

-->**Local variable**

Create a variable inside a function, with the same name as the global variable

eg:

x = "awesome"

def myfunc():

         x = "fantastic"

         print("Python is " + x)

myfunc()

print("Python is " + x)

output: 

Python is fantastic   #it is local variable works only inside the function

Python is awesome     #it is global variable works outside the function also

-->**Global keyword**

if we use global keyword inside the fun means it belongs to global scope

eg:

x="awesome"

def myfunc():

           global x

           x = "fantastic"

myfunc()

print("Python is " + x)

output: Python is fantastic    #we use global inside the fun means,x will get updated 

4.**Data Type**

-->frozenset

A frozenset is an immutable version of a set.

That means:

Elements cannot be added

Elements cannot be removed

Elements cannot be modified

eg:

<img width="717" height="441" alt="image" src="https://github.com/user-attachments/assets/d7afd9e1-6fc1-49c7-8813-d0e8d5cf32cc" />

****5. how to print Random number in python****

Python does not have a random() function to make a random number, but Python has a built-in module called [random] that can be used to make random numbers

Import the random module, and display a random number from 1 to 10:

<img width="422" height="323" alt="image" src="https://github.com/user-attachments/assets/73b6f4a3-d3f8-409d-806e-28918a3b8f65" />










