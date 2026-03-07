
 ****EVERYTHING IS OBJECT IN PYTHON**** (Python is object oriented program)

                                                             ** DAY-1:(03.03.26)**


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


                                                                **   Day-2:(04.03.26)**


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

**6.string**

-->slicing string

<img width="237" height="264" alt="image" src="https://github.com/user-attachments/assets/de69acea-6076-4302-af34-d8963c29e033" />

-->Modify string

<img width="434" height="663" alt="image" src="https://github.com/user-attachments/assets/5a0cfbfb-fc4d-46e7-bff9-e3f4c2484a16" />

<img width="1496" height="188" alt="image" src="https://github.com/user-attachments/assets/906795b1-1b3c-441e-af26-650cd506ef21" />

-->format string

we can't combine string and integer ,so we use format string

<img width="691" height="802" alt="image" src="https://github.com/user-attachments/assets/f24b0841-24b7-4ebf-81f8-a422ebe4e933" />

--String Methods


**1.capitalize:** First character is converted to upper case, and all other characters are converted to lower case.If number start means ,number will come after all other characters get converted to lowercase.


<img width="424" height="427" alt="image" src="https://github.com/user-attachments/assets/90e7954e-8042-4b64-bcd6-e24b28414508" />


**2.casefold()**: The casefold() method returns a string where all the characters are lower case.Both lower() and casefold() output looks similar but for unicode--it is different


<img width="472" height="463" alt="image" src="https://github.com/user-attachments/assets/92204bf4-c564-4f77-ac4a-e4a503267a3c" />


**3.center():** The center() method will center align the string, using a specified character (space is default) as the fill character.


<img width="449" height="179" alt="image" src="https://github.com/user-attachments/assets/3dbdfaba-37e7-4b29-97c8-ae25824520cd" />


**4.count():** The count() method returns the number of times a specified value appears in the string.


<img width="955" height="332" alt="image" src="https://github.com/user-attachments/assets/2310ddb2-e8b7-4049-90b3-4081ee97563b" />


**5.endswith():** The endswith() method returns True if the string ends with the specified value, otherwise False.


<img width="371" height="164" alt="image" src="https://github.com/user-attachments/assets/841acc05-3529-4953-b343-a86c494c6765" />


**6.expandtabs():** The expandtabs() method sets the tab size to the specified number of whitespaces.


<img width="603" height="310" alt="image" src="https://github.com/user-attachments/assets/c5896d09-fb2c-4312-a192-6c7670816adb" />
 

**7.find() and index():** The find() method finds the first occurrence of the specified value.
The find() method returns -1 if the value is not found.

The find() method is almost the same as the [index()] method, the only difference is that the index() method raises an exception if the value is not found.


<img width="632" height="582" alt="image" src="https://github.com/user-attachments/assets/f7559b0e-1f80-4cb1-9719-bba986b381ea" />


**8.format():** The format() method formats the specified value(s) and insert them inside the string's placeholder.The placeholder is defined using curly brackets: {}. The format() method returns the formatted string.


<img width="841" height="292" alt="image" src="https://github.com/user-attachments/assets/769f28e2-3f2b-427d-9af1-16eedda9d807" />


**9.format_map():** The format_map() method formats the specified values of a dictionary and insert them inside the string's placeholders.The format_map() method returns the formatted string.


<img width="767" height="211" alt="image" src="https://github.com/user-attachments/assets/36c5865e-ec13-44fa-b9c9-8804b60bb753" />


<img width="740" height="419" alt="image" src="https://github.com/user-attachments/assets/936e5312-7806-419c-a900-14b53bb6982f" />


**10.isalnum():** The isalnum() method returns True if all the characters are alphanumeric, meaning alphabet letter (a-z) and numbers (0-9).These are not alnum(space)!#%&? etc.


<img width="961" height="333" alt="image" src="https://github.com/user-attachments/assets/0489eb44-ceb1-4a62-b580-bbf9dfcdd10c" />


**11.isalpha():** The isalpha() method returns True if all the characters are alphabet letters (a-z)


<img width="305" height="212" alt="image" src="https://github.com/user-attachments/assets/cf2175b2-c701-45bd-b474-99313eb0e21b" />



**12.isascii():** The isascii() method returns True if all the characters are ascii characters  (a-z)

<img width="504" height="322" alt="image" src="https://github.com/user-attachments/assets/131a914a-ae54-4a70-bf0b-b1b1d7acd637" />

**13.isdecimal():** The isdecimal() method returns True if all the characters are decimals (0-9)


<img width="746" height="304" alt="image" src="https://github.com/user-attachments/assets/f8875308-62bf-4050-a343-ecbb314fe4b5" />


**14.isdigit():** : check whether it contains digit or not(only character 0-9),^2 is also considerd as digit

**15.








**7.boolean**

1.__len__

<img width="455" height="182" alt="image" src="https://github.com/user-attachments/assets/4a0521bc-4ee1-4bba-aa58-63afb56484f8" />

<img width="541" height="213" alt="image" src="https://github.com/user-attachments/assets/5c4336ec-8077-4b1e-b4c7-6236a5c0dd71" />

2.isinstance()

isinstance() is used to check the type of a variable or object.

<img width="518" height="219" alt="image" src="https://github.com/user-attachments/assets/fb6eb7b8-b210-4174-922f-5128b72b2f66" />

**8.Operators**

----->Assignment operator:

1.&=(Bitwise AND assignment)
<img width="205" height="92" alt="image" src="https://github.com/user-attachments/assets/de334587-8b27-4675-9421-65494ee945ab" />


Explaination:

6 in binary = 110

3 in binary = 011

AND result  = 010 = 2

2.|=(Bitwise OR assignment)

<img width="179" height="88" alt="image" src="https://github.com/user-attachments/assets/5ab8cf1f-2f89-4024-85b0-9d0c04c644ff" />

Explaination:

6 = 110

3 = 011

OR = 111 = 7


3.^=(Bitwise EXOR assignment)

<img width="194" height="96" alt="image" src="https://github.com/user-attachments/assets/150766a9-d0f4-411f-ab6a-cc163133503e" />

Explaination:(same value=0,diff value=1)

110

011

---

101 = 5

4.>>= (Right shift assignment)

<img width="162" height="91" alt="image" src="https://github.com/user-attachments/assets/f5554e68-6124-4813-8f73-3e42887e265b" />

Explaination:

16 = 10000

shift right 2 → 00100

5.<<= (Left shift assignment)

<img width="182" height="104" alt="image" src="https://github.com/user-attachments/assets/89ba37a1-e141-4542-acef-c380474cb28e" />


Explaination:

5 = 101

shift left → 1010


6.:= (Walrus operator)

<img width="202" height="82" alt="image" src="https://github.com/user-attachments/assets/1363406c-d623-4806-8980-af64ed59e202" />

Explaination:

x = 3

print(x)

<img width="462" height="151" alt="image" src="https://github.com/user-attachments/assets/e0347f20-0511-4ab5-84e2-35b26be2d209" />

2.Identity operator

Identity operators are used to compare the objects, not if they are equal, but if they are actually the same object, with the same memory location:

**           is,  is not          **


<img width="381" height="204" alt="image" src="https://github.com/user-attachments/assets/9eb224be-941a-4dbb-aef6-d48c94cb7a97" />


<img width="499" height="125" alt="image" src="https://github.com/user-attachments/assets/eed35076-6765-4bf7-b8c1-8fb23f027421" />


3.Membership Operators

**               in,   not in  **

<img width="404" height="164" alt="image" src="https://github.com/user-attachments/assets/ba7b4f9d-31b8-4f94-84db-af3b5a2a69da" />

.
.
.

** HOW TO USE AND & OR**

<img width="786" height="187" alt="image" src="https://github.com/user-attachments/assets/2c5d3e92-733e-4b0e-b4ea-2becceb2b616" />


**9.List**

*ordered,changable,allow duplicate

--> change List Item

<img width="845" height="615" alt="image" src="https://github.com/user-attachments/assets/abbbe1a5-62b9-474a-bf71-7ebac9a7cad3" />

-->Insert Item with specified index

<img width="554" height="236" alt="image" src="https://github.com/user-attachments/assets/e0c324a7-e008-4f35-af63-dac11541b290" />

-->Extend List

<img width="663" height="264" alt="image" src="https://github.com/user-attachments/assets/743f8512-ae95-4b00-b6c7-04a5ce879e12" />


-->Remove() : remove the particular element.If two element has same word,it will remove the 1st word

<img width="825" height="358" alt="image" src="https://github.com/user-attachments/assets/413c7862-6e12-4537-81db-c630fc9ef7d4" />

-->pop() : remove the specified index.if we put only pop () then it will remove the last element.

<img width="753" height="797" alt="image" src="https://github.com/user-attachments/assets/78e2efd6-dc21-4af0-b9f6-f7679b91117d" />

<img width="887" height="251" alt="image" src="https://github.com/user-attachments/assets/280487fd-a5bd-48f6-bea4-4128e368f04e" />


                                                                    **  Day-3:(05.03.26)**


-->del :del will delete the entire list

<img width="703" height="496" alt="image" src="https://github.com/user-attachments/assets/41a91383-0f42-4e15-96fe-8c7858ff59cf" />


-->clear :The [clear()] method empties the list.The list still remains, but it has no content.


<img width="507" height="88" alt="image" src="https://github.com/user-attachments/assets/47531e0d-4146-424e-9d42-9a7462a9d1a6" />


-->List comprehension : List comprehension creates a new list without modifying the original list.


<img width="553" height="485" alt="image" src="https://github.com/user-attachments/assets/c8ae18b2-c590-46e1-a35f-10cea11b3fb6" />


-->sort() : if we use sort() means it will sort the result in ascending order...if we want descending order means use ___.sort(reverse=True)

<img width="991" height="534" alt="image" src="https://github.com/user-attachments/assets/6d7894e0-21c8-4533-a6b3-dd6a0f4012cf" />

-->copy(),list(),[:]
 
<img width="382" height="734" alt="image" src="https://github.com/user-attachments/assets/1bc6981a-f371-4a4c-9239-c3b9967ae9eb" />


-->join two list in 3 ways ( + ,join two lists is by appending all the items from list2 into list1,extend() )

<img width="476" height="423" alt="image" src="https://github.com/user-attachments/assets/d788becb-3ee7-4988-9f5a-7090a95636f5" />


**10.Tuple**

*ordered and unchanged-(immutable),allow duplicate value

       if tuple contains one element compulsoryly to put ("__",)

Tuples are unchangeable, meaning that you cannot change, add, or remove items once the tuple is created.
  
       
<img width="476" height="165" alt="image" src="https://github.com/user-attachments/assets/97ef2a88-8a6e-433e-a60b-99702de98842" />


1.if any modiffication want in tuple ,1st need to convert as list and after change to tuple

2. Add tuple to a tuple: You are allowed to add tuples to tuples, so if you want to add one item, (or many), create a new tuple with the item(s), and add it to the existing tuple

<img width="514" height="129" alt="image" src="https://github.com/user-attachments/assets/14814682-bdf1-4f84-9fa1-e4d0ad98d060" />

3.The [del] keyword can delete the tuple completely:

             thistuple = ("apple", "banana", "cherry")

             del thistuple

             print(thistuple) #this will raise an error because the tuple no longer exists


4. unpacking a tuple

            When we create a tuple, we normally assign values to it. This is called "packing" a tuple

            But, in Python, we are also allowed to extract the values back into variables. This is called "unpacking"

<img width="473" height="172" alt="image" src="https://github.com/user-attachments/assets/66ae0ce0-221b-4ff1-9b5d-a271180c001d" />

5. Using Asterisk*

<img width="663" height="272" alt="image" src="https://github.com/user-attachments/assets/360fca35-d6ce-4b26-9ab3-877ad91fb19a" />

6. join two tuples using (+)

<img width="664" height="162" alt="image" src="https://github.com/user-attachments/assets/dd951d70-ddce-4ab5-a46e-736755fb0dc6" />

7.Multiply Tuples

If you want to multiply the content of a tuple a given number of times, you can use the * operator:

<img width="961" height="157" alt="image" src="https://github.com/user-attachments/assets/86769c19-15d5-4e22-9664-a71bc000ba86" />

8.Tuple method : Python has two built-in methods that you can use on tuples.(count(),index())



**11.set**

unordered,unchangeable,unindexed(mutable---Set items are unchangeable, but you can remove items and add new items)->does not allow duplicate values

1. Add items: add()

2. Add set: update()

3.Add any iterable

<img width="766" height="506" alt="image" src="https://github.com/user-attachments/assets/f95f5ebc-7f34-4d48-9b8e-725d4860e98c" />

4. Remove Item

To remove an item in a set, use the [remove()], or the [discard()]method.


####### Note: If the item to remove does not exist, [discard()] will NOT raise an error but remove will give error ####


<img width="490" height="438" alt="image" src="https://github.com/user-attachments/assets/3b125314-610c-46a3-90aa-5baae8809076" />

5.pop() : in set,pop will remove the element randomly

<img width="562" height="574" alt="image" src="https://github.com/user-attachments/assets/711ea6cc-1600-40d2-b936-089bc9e230b5" />

6.clear() ,del

<img width="507" height="253" alt="image" src="https://github.com/user-attachments/assets/aff717ee-5c55-4d6d-8b2e-6acc4a9f29f3" />

7.join sets

            There are several ways to join two or more sets in Python.

                 The [union()] and [update()] methods joins all items from both sets.

                 The [intersection()] method keeps ONLY the duplicates.

                 The [difference()] method keeps the items from the first set that are not in the other set(s).

                 The [symmetric_difference()] method keeps all items EXCEPT the duplicates.

-->union {or} (|) 

<img width="890" height="589" alt="image" src="https://github.com/user-attachments/assets/155345a6-0f4b-439f-b0e1-13444090a1f3" />

--> update()

                                           both union and update are same.both will remove the duplicate

                                           The [update()] method inserts all items from one set into another.

                                           The [update()] changes the original set, and does not return a new set.

<img width="464" height="454" alt="image" src="https://github.com/user-attachments/assets/a57570f2-c11b-443c-bdd0-acc3da992e3c" />


8.frozenset

                         frozenset is an immutable version of a set.

                         Like sets, it contains unique, unordered, unchangeable elements.

                         Unlike sets, elements cannot be added or removed from a frozenset.

<img width="986" height="203" alt="image" src="https://github.com/user-attachments/assets/e9375d83-0bd2-4c4d-a7fb-fa82f1237a6f" />


**12.Dictionaries**

                                     stored as a key : value pairs

                                     dictionary is a collection which is ordered*, changeable and do not allow duplicates.

                                     if duplicate present in the dictionary means it will overwrite by the new values

1.accessing item

You can access the items of a dictionary by referring to its key name, inside square brackets or **using get()**

<img width="328" height="360" alt="image" src="https://github.com/user-attachments/assets/41575372-04b0-4669-8a3d-71f21d2aa2a5" />

2.get keys

The [keys()] method will return a list of all the keys in the dictionary.

<img width="930" height="309" alt="image" src="https://github.com/user-attachments/assets/2d7a4bf2-b836-401c-b17b-31ce457508c6" />

3.get values

The [values()] method will return a list of all the values in the dictionary

<img width="860" height="316" alt="image" src="https://github.com/user-attachments/assets/9e0edf5d-7c37-4fa8-b571-5768ec254420" />

4.get items

The [items()] method will return each item in a dictionary, as tuples in a list.

<img width="1182" height="316" alt="image" src="https://github.com/user-attachments/assets/b747f3e7-927d-4fae-8d6f-82675c594e0e" />

5.change value and update dictionary [ add item and update dictionary] both had same procedure

<img width="992" height="471" alt="image" src="https://github.com/user-attachments/assets/5067c927-a754-4c88-9948-cdd5645931bc" />


6.Remove dictionary items

                    1.pop(): The [pop()] method removes the item with the specified key name.

                    2.popitem(): The [popitem()] method removes the last inserted item.

                    3.del : The [del] keyword removes the item with the specified key name.

                    4. clear : The [clear()] method empties the dictionary

<img width="752" height="670" alt="image" src="https://github.com/user-attachments/assets/aea27633-5e18-4995-bfff-2cc63f6d7de6" />

7.copy a dictionary

we cannot copy a dictionary simply by typing dict2 = dict1, because: dict2 will only be a reference to dict1, and changes made in dict1 will automatically also be made in dict2.

*There are ways to make a copy, one way is to use the built-in Dictionary method [copy()].

*Another way to make a copy is to use the built-in function [dict()].

<img width="711" height="227" alt="image" src="https://github.com/user-attachments/assets/613bfec5-10ed-49ef-9731-d3deac17e289" />


                                                                           **Day-4:(06.03.26)**



**13.conditional statement**

1. pass statement

                                   The pass statement is useful in several situations:

                                               When you're creating code structure but haven't implemented the logic yet

                                               When a statement is required syntactically but no action is needed

                                               As a placeholder for future code during development

                                               In empty functions or classes that you plan to implement later

<img width="362" height="134" alt="image" src="https://github.com/user-attachments/assets/60158efe-4f1d-4903-9199-76ee25c3bb7f" />

2. match condition

<img width="497" height="433" alt="image" src="https://github.com/user-attachments/assets/bbecee22-b607-4cd3-827b-6a386364753e" />

3.break : With the [break] statement we can stop the loop even if the while condition is true

<img width="303" height="168" alt="image" src="https://github.com/user-attachments/assets/eeeda977-4ac6-4707-9818-67bc384b42e6" />

4.continue :With the [continue] statement we can stop the current iteration, and continue with the next

<img width="643" height="210" alt="image" src="https://github.com/user-attachments/assets/961a8b35-3da2-43d8-8d47-c3cc70f94a93" />

5. in for loop if break come means else part will no executed
 
<img width="626" height="183" alt="image" src="https://github.com/user-attachments/assets/19f44ec8-366e-4ce9-83d0-d531a9ba0489" />




**14.Functions**

Function is a reusable block of code used to perform a specific task in Python. It helps reduce code repetition and improves readability.

<img width="1107" height="842" alt="image" src="https://github.com/user-attachments/assets/549e7c1a-4f71-4c17-9035-4c3cc32db773" />


1.parameter vs argument

<img width="766" height="104" alt="image" src="https://github.com/user-attachments/assets/b98e1041-2157-4d87-99bc-2f814b36a455" />


<img width="957" height="942" alt="image" src="https://github.com/user-attachments/assets/fc01e280-1e25-44cc-9d72-be097c85a349" />

-->By default it takes,if any argument is not passed but called in fun means 

<img width="340" height="194" alt="image" src="https://github.com/user-attachments/assets/c1787248-0144-40d0-bd9a-8d69c17ab320" />


2.*args & *kwargs

*args= used  when no.of arguments are unknown---->tuple

*kwargs= do know how many keyword arguments are passed---->dictionary

3.Python scope(L-E-G-B)

                                               1. Local - Inside the current function
                                                
                                               2. Enclosing - Inside enclosing functions (from inner to outer)
                       
                                               3. Global - At the top level of the module
           
                                               4. Built-in - In Python's built-in namespace

<img width="994" height="189" alt="image" src="https://github.com/user-attachments/assets/e20b71d1-5d2b-4040-b803-bdae5a53da00" />

<img width="737" height="190" alt="image" src="https://github.com/user-attachments/assets/90f25cdd-8df8-48f5-bf37-1bbd7dddfb3f" />

4.Decorators:(wrapping concept is call decorator)----Decorator = a function that adds extra functionality to another function without modifying it.

                                  Decorators let you add extra behavior to a function, without changing the function's code.

                                  A decorator is a function that takes another function as input and returns a new function.

5.Lambda :

                                 A lambda function is a small anonymous function.

                                 A lambda function can take any number of arguments, but can only have one expression.

<img width="430" height="351" alt="image" src="https://github.com/user-attachments/assets/9fdd6543-4fa7-447c-b7db-cbe1774d17ca" />


<img width="690" height="657" alt="image" src="https://github.com/user-attachments/assets/7923bc1a-e405-4a36-852d-558f4e3caa64" />

6.Recursion :a function calling itself

<img width="730" height="915" alt="image" src="https://github.com/user-attachments/assets/32fb3222-2624-4c35-984d-116f6db6a0b7" />

7.Generator (uses 'Yields' instead of return)

Function that behaves like an iterator(it can be used in a for loop)

pause a function,returns a value , then resumes the function

Iterate without loading everything into memory(ex: reading large files)



