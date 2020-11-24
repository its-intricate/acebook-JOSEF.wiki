# Create a new project using intelliJ

## Creating a Project
Open intelliJ and click new project
In project SDK if there's no Project SDK there already then you can add one or change it to the one you want
* Don't create from template for this one
* Give your project the title HelloWorld and change location if you want
* Click Finish

## Creating a class
* You should have a src folder, right click and go to new or click and press **command n** and create a new java class
* Name it HelloWorld and hit enter
* Your class should have: 
``` 
public class HelloWorld {
}
```

## Creating a main() Method
* The entry point for any java application is the _main()_ method
* Type the following in your class
```
public static void main(String[] args) {
}
```
([This](https://www.geeksforgeeks.org/understanding-public-static-void-mainstring-args-in-java/) explains what that line means)

## Print Hello World
* You can print Hello World in terminal by putting this within the curly braces
```
System.out.println("Hello World");
```
* To run press **control shift r**

### Final code
```
public class HelloWorld {
    public static void main(String[] args){
        System.out.println("Hello World");
    }
}
```

## Compiling and running in terminal
* If you're using a text editor create a file called 'HelloWorld.java' in your directory
* Make sure you're in the same directory as the file you want to run
* Compile your file by entering
``` javac HelloWorld.java ``` (the name of the file)
* Run your file by entering 
``` java HelloWorld ``` (the name of the class)







