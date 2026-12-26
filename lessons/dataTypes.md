---
path: "/dataTypes"
title: "Learn Data Types"
order: "3A"
section: "Learn Java"
description: "Learn Java"
icon: "coffee"
---

Before exploring data types, let’s look at variables and constants.

## Variable

A variable is a named place to store a value. Here are two examples of variable types in Java.

- **int** stores integers such as 7 or -3.
- **float** stores floating-point numbers such as 7.33f or -3.77f.

## Constant

As its name suggests, a **constant** has a fixed value.
In Java, a variable declared with `final` can be assigned only once.
A **literal** is a value written directly in the code, such as `7` or `true`.

## Data Types

A data type determines which values a variable can hold and which operations you can perform on those values.

![data-types](./images/dataTypes.png)

Java has two categories of data types.

1. **Primitive data types** include boolean, char, byte, short, int, long, float and double. These predefined types are the building blocks of more complex data types.

2. **Non-primitive data types**: The non-primitive data types or reference data types include Classes, Objects, Interfaces, Strings, and Arrays. They have null as default value.

In Java, you must declare a variable before you use it.

# Primitive Data-Type 

These are the building blocks of data manipulation. In Java, these are the most basic data types. 

These are of `8 types`:

|Data Types   |Default Value    |Default Size   |
|-------------|-----------------|---------------|
|boolean      |false            |1 bit          |
|char         |'\u0000'         |2 byte         |
|byte         |0                |1 byte         |
|short        |0                |2 byte         |
|int          |0                |4 byte         |
|long         |0L               |8 byte         |
|float        |0.0f             |4 byte         |
|double       |0.0d             |8 byte         |

1. **Boolean Data Type** A boolean variable stores either true or false. It is often used as a flag to indicate whether a condition holds.
```java
boolean a = false;
```
2. **Byte Data Type** : It is an 8-bit signed 2's complement integer. Its value-range lies between -128 to 127 (inclusive). Its default value is 0. The byte data type is used to save memory in large arrays where the memory savings are most required. It saves space because a byte is 4 times smaller than an integer. It can also be used in place of "int" data type.
```java
byte a = 10;
byte b = -20;
``` 
3. **Short Data Type** : It is a 16-bit signed 2's complement integer. Its value-range lies between -32,768 to 32,767 (inclusive). Its default value is 0. A short data type is 2 times smaller than an integer.
```java
short a = 10000;
short b = -5000;  
```
4. **Int Data Type** : It is a 32-bit signed 2's complement integer. Its value-range lies between - 2,147,483,648 (-2^31) to 2,147,483,647 (2^31 -1) (inclusive). Its default value is 0. It is generally used as a default data type for integral values.
```java
int a = 100000; 
int b = -200000;
```
5. **Long Data Type** : It is a 64-bit 2's complement integer. Its value-range lies between -9,223,372,036,854,775,808(-2^63) to 9,223,372,036,854,775,807(2^63 -1)(inclusive). Its default value is 0. The long data type is generally used when the integer that we have to store exceeds the range provided by int data type.
```java
long a = 100000L;
long b = -200000L; 
```
6. **Float Data Type** A float is a 32-bit, single-precision IEEE 754 floating-point number. Using floats can save memory in large arrays. The default field value is 0.0f.
```java
float f1 = 234.5f ;
```
7. **Double Data Type** : It is a double-precision 64-bit IEEE 754 floating-point number. This is also generally used for decimal values just like float. The double data type also should never be used for precise values, such as currency. Its default value is 0.0d.
```java
double d1 = 12.3;
```
8. **Char Data Type** : It is a single 16-bit Unicode character. Its value-range lies between '\u0000' (or 0) to '\uffff' (or 65,535 inclusive). It is used to store characters.
```java
char letterA = 'A';
``` 

# Non-Primitive Data-Type

These are created by programmers, unlike primitive data types which are already built-in. These are used to store a group of values for eg, Arrays, in arrays we store a group of data, another eg is list. Therefore, these are also known as advanced data types in Java. When we define a variable of non-primitive data types, it references a memory location where data is stored in the heap memory. That's why, a non-primitive data type is also known as reference data type in Java or simply object reference variable.

Non-Primitive data types are created by instantiation, i.e, an object is created. This object reference variable lives on the stack memory and the object to which it points always lives on the heap memory. The stack holds a pointer to the object on the heap.

This object can have more than one reference variable, and if we make changes on the data of the object through one reference variable the actual object gets changed and this changed objects's data is changed in all the variables that are pointing(or referencing) to this object.

Let's see some of its types:

1. **Class** : Every class is considered a user-defined data type as a user creates a class. In Java programming, a class is basically a user-defined data type that acts as a template for creating objects of identical type. It represents the common properties and actions (functions) of an object.
```java
public class GitHub
 { 
   // class body.
 }
 ```
2. **Object** Every object has state, behavior and identity.
```java
Person p = new Person();
```
3. **String** : A String is also a class. It represents a sequence of characters like Shuaib, A123, etc. The simplest way to create a string object is by assigning a sequence of characters to a String variable.
```java
String str = "India";
```
4. **Arrays** : It is an Object which is used to store multiple data of same data type. It can store Primitive as well as Non-Primitive data in it. 
```java
int [] numbers;
Student [] x; // Student is a name of class.
```
5. **Interface** An interface defines a contract that a class can implement. The example below declares a method named `print`.
```java
interface printnum{
    void print();
}
```
