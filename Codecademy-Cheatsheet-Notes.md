[Resource](https://www.codecademy.com/learn/learn-java/modules/learn-java-hello-world/cheatsheet)
1. [Hello World](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes#hello-world)
2. [Variables](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes#variables)
3. [Object Oriented Java](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes#object-oriented-java)
4. [Conditionals and Control Flow](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes#conditionals-and-control-flow)
5. [Arrays and ArrayLists](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes#arrays-and-arraylists)
6. [Loops](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes#loops)
7. [String Methods](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes#string-methods)
8. [Inheritance and Polymorphism](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes#inheritance-and-polymorphism)
9. [Debugging](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes#debugging)

# Hello World
* printing to the console
`System.out.println("Hello, world!");`

* comments
`// I am a single line comment!`
```
/*
I am a 
multi-line comment!
*/
```

### `Main()` Method
In Java, every application must contain a `main()` method, which is the entry point for the application. All other methods are invoked from the `main()` method.
The signature of the method is `public static void main(String[] args) { }`. It accepts a single argument: an array of elements of type String.

### Classes
A Java program must have one class whose name is the same as the program filename.
```
// in Person.java
public class Person {
  
  public static void main(String[] args) { 
    System.out.println("I am a person, not a computer."); 
  } 
}
```

# Variables
In Java, the type of a variable is checked at compile time. This is known as static typing. It has the advantage of catching the errors at compile time rather than at execution time.
Variables must be declared with the appropriate data type or the program will not compile.
***

* boolean `boolean isMarried = false;`
***

* strings `String name = "Bob";`
> use double quotes " "

> When comparing, use .equals() instead of == as Strings are not primitive
***

* integers `int num1 = 10;`
***

* single characters `char answer = 'y';`
> use single quotes ' '
***

* floats `float k = (float)12.5;`

# Object Oriented Java
### Instances
Java classes contain a constructor method which is used to create instances of the class.
The constructor is named after the class. If no constructor is defined, a default empty constructor is used.
```
public class Person {
  int age;
  String name;
  
  // Constructor method
  public Person(int age, String name) {
    this.age = age;
    this.name = name;
  }
  
  public static void main(String[] args) {
    Person Bob = new Person(31, "Bob");
    Person Alice = new Person(27, "Alice");
  }
}
```
### Methods
In Java, methods are defined with a method signature, which specifies the scope (private or public), return type, name of the method, and any parameters it receives.
```
public int sum(int a, int b) {
  return(a + b);
}
```

# Conditionals and Control Flow
- to be added

# Arrays and ArrayLists
### Fixed Arrays
Arrays are fixed in size and their elements are ordered.
In Java, an array can be created in the following ways:
* Using the `{}` notation, by adding each element all at once. `int[] age = {20, 21, 30};`
* Using the `new` keyword, and assigning each position of the array individually.
```
int[] marks = new int[3];
marks[0] = 50; 
marks[1] = 70;
marks[2] = 93;
```

### Dynamic ArrayLists
In Java, an `ArrayList` is used to represent a dynamic list.
An `ArrayList` allows flexibility by being able to both add and remove elements.
```
// import the ArrayList package
import java.util.ArrayList;
 
// create an ArrayList called students
ArrayList<String> students = new ArrayList<String>();
```

To add elements to an ArrayList, you use the `add()` method.
```
students.add("John");
students.add("Lily");
students.add("Samantha");
```
To remove elements from an ArrayList, you use the `remove()` method either directly specifying the element or its index.
```
students.remove(2);
students.remove("Lily");
```

# Loops
When creating a `for-each` statement, you must include the `for` keyword and two expressions inside of parentheses, separated by a colon. These include:
1. The handle for an element we’re currently iterating over.
2. The source array or ArrayList we’re iterating over.
```
int[] numbers = {1, 2, 3, 4, 5};

for (int num : numbers) {  
    System.out.println(num);
}
```

# String Methods
* `length()`
* `concat()`
* `equals()` and `.equalsIgnoreCase()`
* `indexOf()`
* `charAt()`
* `toUpperCase()` and `toLowerCase()`

# Inheritance and Polymorphism
### Inheritance
This allows for one class (child class) to inherit the fields and methods of another class (parent class). When defining a child class in Java, we use the keyword `extends` to inherit from a parent class.
```
class Animal {}

class Dog extends Animal {}
```

### `Main()` Method
In simple Java programs, you may work with just one class and one file. However, as your programs become more complex you will work with multiple classes, each of which requires its own file. Only one of these files in the Java package requires a main() method, and this is the file that will be run in the package.

For example, say we have two files in our Java package for two different classes:
1. Shape, the parent class.
2. Square, the child class.

If the Java file containing our Shape class is the only one with a main() method, this is the file that will be run for our Java package.
```
// in Shape.java
class Shape {
  public static void main(String[] args) {
    Square sq = new Square();
  }
}
 
// in Square.java
class Square extends Shape {}
```

### `super()`
In Java, a child class inherits its parent’s fields and methods, meaning it also inherits the parent’s constructor. Sometimes we may want to modify the constructor, in which case we can use the super() method, which acts like the parent constructor inside the child class constructor.
```
class Animal {
  String sound;
  
  Animal(String snd) {
    this.sound = snd;
  }
}

class Dog extends Animal {
  Dog() {
    super("woof");
  }
}
```
Alternatively, we can also completely override a parent class constructor by writing a new constructor for the child class.
```
Dog() {
  this.sound = "woof";
}
```

### Protected and Final keywords
We can use the protected and final keywords to control child class access to parent class members.

`protected` keeps a parent class member accessible to its child classes, to files within its own package, and by subclasses of this class in another package.

Adding `final` before a parent class method’s access modifier makes it so that any child classes cannot modify that method - it is immutable.
```
class Student {
 
  protected double gpa;
  // any child class of Student can access gpa 
  
  
  final protected boolean isStudent() {
    
    return true;
    
  }
  // any child class of Student cannot modify isStudent()
}
```

### Polymorphism
Polymorphism allows a child class to share the information and behaviour of its parent class while also incorporating its own functionality. This allows for the benefits of simplified syntax and reduced cognitive overload for developers.
```
class Animal {
  public void greeting() {
    System.out.println("The animal greets you.");
  }
}

class Cat extends Animal {
  @Override
  public void greeting() {
    System.out.println("The cat meows.");
  }
}
 
class MainClass {
  public static void main(String[] args) {
    Animal animal1 = new Animal();
    Animal cat1 = new Cat();

    animal1.greeting();
       > "The animal greets you."

    cat1.greeting();
       > "The cat meows."
  }
}
```

### Child Classes in Arrays and ArrayLists
Polymorphism allows us to put instances of different classes that share a parent class together in an array or ArrayList.
```
class Animal {}

class Dog extends Animal {}

class Cat extends Animal {}

class Pig extends Animal {}

cat1 = new Cat();
dog1 = new Dog();
pig1 = new Pig();
 
Animal[] animals = {cat1, dog1, pig1};
 
for (Animal animal : animals) {
  animal.sound();
}
```

# Debugging
- to be added

[Back to Top](https://github.com/its-intricate/acebook-JOSEF/wiki/Codecademy-Cheatsheet-Notes)