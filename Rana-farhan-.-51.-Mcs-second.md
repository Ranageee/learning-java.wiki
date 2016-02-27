What is Class?

A class, in the context of Java, are templates that are used to create objects, and to define object data types and methods. Core properties include the data types and methods that may be used by the object. All class objects should have the basic class properties. Classes are categories, and objects are items within each category.

Class className { methords; variables;

}

Q.2 Difference between local and class variable:

where declared : local variable: in method , constructor , or block. class variable: in a class , but outside a method . must be declaed static. typically also final.

used local variable: local variables hold vaues used in computations in method. class variable: class variable are mostly used for constants, ariavles that never change from their initaial value/

lifetime: local variable: created when method or constructor is entered. destroyed on exit. class variable: created when the program starts. destryoyed when the program stpos.

declarations: local variable: declare before use anywhere in a method or block. class variable: decare anywhere at class level eith static.

initial value: local variable: none. must be assigned a balue before the first use. class variable: same as instance bariable and it addition can be assigned balue in special static initializer block.

name syntax local variable: standard rules. class variable: static putlic final bariables are all uppercase. otherwise normal naming conventions. alternatively prefix the variable with c ir something similar.

Q3. what is constructor?

A constructor is a bit of code that allows you to create objects from a class. You call the constructor by using the keyword new, followed by the name of the class, followed by any necessary parameters. For example, if you have a student class, you can create new objects of this type by saying new student(). types of constructor: 1. Parameterised constructor 2. default of java constructor

public class student{

student=new student()

}

Q4. Access modifiers

1.Public Access Modifier 2.Private Access Modifier 3. Protected Access Modifier