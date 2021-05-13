# 01 Building Blocks of Class

## Class

```C#
public class Warrior 
{
    // ...
}
```

## Object

- Instance of a class.

```C#
Warrior theGoodGuy = new Warrior();
```

## Fields and Properties

Fields

- Fields are only used in the internal logic of the class.
- Fields donot use public access modifier rather use private access modifier
- Fields are camelCase (official convention), however some use underscore (_) in front of the name

Properties

- public access modifier for properties
- properties are PascalCase
- properties are external variables of a class

```C#
public class Warrior 
{
    // fields
    private int height;
    private int weight;

    // properties
    public int Height { get; set; }
    public int Weight { get; set; }
}
```

## Methods

- Methods are actions of an object
- Methods have access modifier (public, private)
- Methods have a return type (void, int, string, object)
- Methods have arguments passed in

```C#
public class Warrior 
{
    // ...
    // method
    public void Greetings(string name)
    {
        System.Console.WriteLine($@"Greetings, {name}!");
    }
}

public class EntryPoint
{
    // main method
    static void Main()
    {
        Warrior theGoodGuy = new Warrior();
        theGoodGuy.Greetings("Ash");
    }
}
```

## Constructors

- Constructors cosntruct the class.
- Constructors are used to give some initial values to properties/fields of the class, or to perform any actions that must be performed at the time of creation of class.
- Constructors just have two things, access modifier and a name, almost always constructors are public and always name of constructor is the same as the name of the class.
- Constructors have similarity with methods, constructors can have arguments which are initial values which you want to give to the objects at the time it is created.

```C#
public class Warrior 
{
    // ...
    // properties
    public int Height { get; set; }    
    public int Weight { get; set; }    
    public int Name { get; set; }    

    // constructor
    // constructor with arguments height weight name
    public Warrior(int height, int weight, int name)
    {
        Height = height;
        Weight = weight;
        Name = name;
    }
}
```

## Namespaces

- Structuring The files in our project.
- Creating a new file for each class is good practice.
- Name of your class file must follow the name of the class within them.
- Order your class files in folders / Namespaces.
- Namespace is a way to order your class within you code. you use folders to order your classes as files and you use namespaces to do exact same ordering of your classes just you are doing it in your code.
- We wrap entire class in a namespace.
- Name of the namespace must be same as the name of the folder in which your class is contianed.
- Namespaces can also have subnamespaces, just like folders
- Folder `Characters` which contains subfolder Warriors, this subfolder further contains `Warrior.cs` class file
- In Visual Studio when you create a class it automatically recieves/genrates a proper namespace for class which starts with project foldername. This is handy when you working in multiple projects simultaneously.

```C#
namespace CSharpOOP.Characters.Warriors
{
    public class Warrior
    {
        // ...
    }
}
```
