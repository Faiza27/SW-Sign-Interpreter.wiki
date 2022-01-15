## Introduction:
Python is a scripting language and it is quite simple.To ensure properly formatted code,the python language has some programming guidelines outlined in PEP8- for example consistent indentation,a specific line length etc.It was designed with an emphasis on code readability,and its syntax allows programmers to express their concepts in fewer lines of code.We are going to use python 3 version for our project



## Variable Naming Convention:
A variable can have a short name with lower case (like x and y) or a more descriptive name (age, carname, total_volume). In python variable we don’t have to define the type of variable. We can also use camelCase for python variable naming convention.
We will follow the camelCase pattern for variable naming. 
Example:

                                     totalSalary;
                                     averageMarks;

Rules for Python variables:
* A variable name must start with a letter or the underscore character
* A variable name cannot start with a number
* A variable name can only contain alpha-numeric characters and underscores (A-z, 0-9, and _ )
* Variable names are case-sensitive (age, Age and AGE are three different variables).
 
 






## Method  and Class naming convention:
Method names should have lowercase letters with words separately by underscores. To avoid name clashes with subclasses, use two leading underscores to invoke Python’s naming convention. Non-public method should begin with a single underscore.
Class name start with camelCase.
For example:

                                         class ImageLabel(object):#This is class
                                             def next_frame(self):#This is method
                                                 print("This is our image Frame")
                                             image = ImageLabel()
                                             image.next_frame()
                                             Output: This is our Image Frame








## Constant Naming Convention:

Constants are usually defined on a module level and written in all capital letters with underscores separating words.
### Example:
            PI = 3.14
            MAX_NUMBER = 1000


## Instance Variables
* Instance variable names should be all lower case
* Words in an instance variable name should be separated by an underscore
* Non-public instance variables should begin with a single underscore
* If an instance name needs to be mangled, two underscores may begin its name

### Example:
               In the Shark class example below, name and age are instance variables:

                             class Shark:
                                 def __init__(self, name, age):
                                     self.name = name
                                     self.age = age

## Class variables 
* Class variable names should be all lower case

### Example:
               class ImageLabel(object):
                     image = ImageLabel()
                   


## Object naming Convention:

There are certain rules we need to follow while we are deciding a name for the Object in python.
*  We should use all lowercase while deciding a name for an Object.
* Choose a very short name.
* If there are multiple words in your object name then they should be separated by an underscore(_).
### Example
            class EmployeeSalary:
                  def __init__(self, name, salary):
                    self.name = name
                    self.salary = salary

            employee= EmployeeSalary("John",1200)

## Package Naming Convention:
* Package names should be all lower case
* When multiple words are needed, an underscore should separate them
* It is usually preferable to stick to 1 word names
* Name should be related to  the actual package.



### Example:  
              import pkg.mod1
              

## Modules:
* Module names should be all lower case
* When multiple words are needed, an underscore should separate them
* It is usually preferable to stick to 1 word names

* When using a function from a module, use the syntax: **module_name.function_name.**
### Example:
              import mymodule

              mymodule.greeting("Jonathan")

## Method Arguments:
* Instance methods should have their first argument named ‘self’.
* Class methods should have their first argument named ‘cls’

### Example:
             class ImageLabel:
                 def load(self,image):
                     return 'instance method called', self

             @classmethod             # The @classmethod form is a function decorator 
                 def class_method(cls):
                     return 'class method called', cls



## Indentation:

Indentation refers to the spaces at the beginning of a code line. Python uses indentation to indicate a block of code. In this project, we will use 4 spaces per indentation level. 
### Example:
             if number % 2 == 0: 
                 print(“Even number”) 
 
## Blank Lines:
* Leave 2 blank lines between class definitions and module-level functions.
* Leave 1 blank line between methods in a class.
* Use blank lines as needed in functions, methods, and modules to visually split up logical blocks of code.
### Example:
              import re
              import glob
              import sys

              import requests
              import scrapy

              from flask import Flask
              from my_local_module import MyClass


              def top_level_function1():
                  pass


              def top_level_function2():
                  pass


              class TestClass(object):
    
                  def class_method1():
                      pass

                  def class_method2():
                      pass


             class TestClass2(object):
    
                 def class2_method1():
                     pass

                 def class2_method2():
                     pass



## Imports:
* Python modules can get access to code from another module by importing the file/function using the import keyword. 
* Always put the imports at the top of the file before module globals and constants
* Imports should be on separate lines
### Example: 
                 #Yes
                 import os
                 import sys
 
                 #No
                 import os, sys

* Group imports in the following orders:
 > 1. Standard library imports.
 > 2. Related library imports.
 > 3. Local library specific imports.
### Example:

                   #Standard system imports
                   import re
                   import glob
                   import sys

                   #Related third party imports
                   import requests
                   import scrapy
                   from flask import Flask

                   #Local application/library specific imports
                   from my_local_module import MyClass1, MyClass
              
## String Quotes:
In python, Single quote and double quote both are allowed for wrapping Strings. However we’ll use double quotes to contain Strings.
### Example:
                 string = “This is a string”


## Comments:
Comments are used to explain the codes for better understanding. Usually we’ll comment using # followed by a single space.
### Example:
            # Add two numbers
            Sum = first_number + second_number

Multi-line comments don’t really have any special syntax. We can insert # for each line or docstrings can be used for multi-line comments. In our project, we’ll stick to docstrings for multi-line comments.

## Docstrings:
Docstrings are used for documentation purposes. We’ll use docstrings for all public modules, functions, classes, and methods. Docstrings are not necessary for non-public methods. <br>
Docstring comments should consist of a short summary line, optionally (but usually) followed by a blank line, then additional paragraphs with further explanation.
### Example:
             """
             This is a multi-line comment.
             We can use this for
             documentation purposes.
             """

