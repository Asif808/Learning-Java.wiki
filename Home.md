# M.Asif 
# Roll no.12



#Q.1 What is class in java?

A class in the context of Java are templates that are used to create objects
and to define object data types and methods. Core properties include the data 
types and methods that may be used by the object. All class objects should have
the basic class properties. Classes are categories and objects are items within
each category.

**A class declaration is made up of the following parts: **

1.Modifiers  
2.Keywords  
3.Class name   
4.Class body within curly brackets {}  

#Q.2 Difference between local and class variables?

### Local variables:
Variables defined inside methods, constructors or blocks are called local variables.
The variable will be declared and initialized within the method and the variable will be
destroyed when the method has completed.

### Class variables:
Class variables are variables declared with in a class, outside any method, with the static keyword.
Class variables only have one copy that is shared by all the different objects of a class.

# Q.3 What is constructor?

Constructor in java is a special type of method that is used to initialize the object.

Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.

### Rules for creating java constructor

There are basically two rules defined for the constructor.

1.Constructor name must be same as its class name
2.Constructor must have no explicit return type

### Types of java constructors

There are two types of constructors:

1.Default constructor (no-arg constructor)
2.Parameterized constructor

# Q.4 What is getter and setter?
### Getter:
Getter is a methods that provide access to an object's instance variables. Simple classes often have getters that return the associated instance variable and nothing more.

### Setter:
Setter is a methods that provider the caller with an opportunity to update the value of a particular instance variable.

# Q.5 Java access modifiers?

Java provides a number of access modifiers to set access levels for classes, variables, methods and constructors. The four access levels are:

1.Visible to the package. the default. No modifiers are needed.

2.Visible to the class only (private).

3.Visible to the world (public).

4.Visible to the package and all subclasses (protected).

### 1. Default Access Modifier

Default access modifier means we do not explicitly declare an access modifier for a class, field, method, etc.

### 2. Private Access Modifier

Methods, Variables and Constructors that are declared private can only be accessed within the declared class itself.

### 3. Public Access Modifier

A class, method, constructor, interface etc declared public can be accessed from any other class. Therefore fields, methods, blocks declared inside a public class can be accessed from any class belonging to the Java Universe.

### 4. Protected Access Modifier

Variables, methods and constructors which are declared protected in a superclass can be accessed only by the subclasses in other package or any class within the package of the protected members' class.