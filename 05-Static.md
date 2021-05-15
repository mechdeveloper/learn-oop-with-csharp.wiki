# 05 - Static

- `static` keyword is a very special keyword which makes a class or member of a class usable without the need of instance of that class.
- `static` fields are variables of class itself not to the instance of class
- you cannot use `this` keyword on a static member of a class, you can use name of the class. When you are using static members inside their own classes don't use the class name infront of them if that is what you prefer
- naming convention for `static` fields is camelCase just like normal fields
- `static` fields, members are shared b/w all instances of the given class
- `static` properties - can be used in the same manner just like normal properties to envelope the `static` field (fields in general must be private)

```C#
public class Warrior
{
    private static int idCounter;
    public static int IdCounter
    {
        get
        {
            return idCounter;
        }

        private set 
        {
            idCounter = value;
        }
    }

    public Warrior()
    {
        // you cannot use `this` keyword for static fields
        IdCounter++; // you can use class name for static fields if you prefer
    }
}
public class EntryPoint
{
    Warrior firstWarrior = new Warrior();
    Console.WriteLine(Warrior.IdCounter); // Notice here we are not using instance of class rather directly using class to access static field id
}
```

## Constants on C# - Const are ReadOnly, diff b/w static and readonly and const

- `static` keyword allow us to have a shared field variable b/w all instances of a given class
- `readonly` are set during runtime and can be different for different instance of the class
- `readonly` once we assign a value to a constant it can never be changed
- A `readonly` field cannot be assigned to (except in a constructor or a variable initializer)
- you should have somelogic in the code which should assign some proper value to the `readonly` constant before it is accessed
- every instance of a class can have a different value of `readonly` constant which is very userful and can never be changed
- `const` - there are another type of constant denoted by keyword `const`, `const` are static by default and its value must be set in the code immediately directly when we create this constant, `const` are same for all instances of the class and are never changed
- `const` naming convention is that the names must be all Caps, if you have more than one word you should use (_) underscore b/w the words of the const name
- `const` are generally used for default values
- we cannot assign objects to a `const` constant
- we can assgin objects to a `readonly`

```C#
public class Warrior
{
    private const int DEFAULT_HEIGHT = 180; // value of const must be assigned directly 
    private const int DEFAULT_WEIGHT = 70;
    private const string DEFAULT_NAME = "Young Warrior";
    private const int DEFAULT_AGE = 18;
    private readonly Sword DEFAULT_SWORD_WEAPON = new Sword(); // we cannot assign objects to a `const` constant,  we can assgin objects to a `readonly` 

    private static int idCounter;
    private readonly int id;
    private int age;
    private Sword swordWeapon;

    public int Age { get; set; }
    public Sword SwordWeapon { get; set; }

    public static int IdCounter
    {
        get
        {
            return idCounter;
        }

        private set 
        {
            idCounter = value;
        }
    }

    public int ID
    {
        get
        {
            return this.id;
        }
        // id is readonly we cannot use set accessor here but we can set the value inside constructor
    }

    public Warrior()
    {
        // you cannot use `this` keyword for static fields
        IdCounter++; // you can use class name for static fields if you prefer

        this.id = IdCounter; // assigning the readonly value in the constructor 
        this.Age = DEFAULT_AGE;
        this.SwordWeapon = DEFAULT_SWORD_WEAPON;
    }
}
public class EntryPoint
{
    Warrior firstWarrior = new Warrior();
    Warrior secondWarrior = new Warrior();
    Warrior thirdWarrior = new Warrior();
    Console.WriteLine(firstWarrior.ID);
    Console.WriteLine(secondWarrior.ID);
    Console.WriteLine(thirdWarrior.ID);
}
```

## Static Methods

- we can also have static methods
- static methods cannot use members of the class unless they are static
- `this` keyword is unavailable inside static method and it makes sense as static members donot depend on instance of the class and we can use them without instantiating a class
- `static` methods are used as utility methods, they do something that is independent of the instance of a class

Note: We can pass object/specific instance of the class as an argument to `static` class and utilize the values of that specific instance/object inside `static` class if required, in this way we can use non staic fileds of the object/instance passed as an argument but this makes static methods dependent on passed arguments and defeats whole purpose of static method.

```C#
public class Warrior
{
    private const int DEFAULT_HEIGHT = 180; // value of const must be assigned directly 
    private const int DEFAULT_WEIGHT = 70;
    private const string DEFAULT_NAME = "Young Warrior";
    private const int DEFAULT_AGE = 18;
    private readonly Sword DEFAULT_SWORD_WEAPON = new Sword();

    public static void GetDefaultValues(Warrior warrior)
    {
        Console.WriteLine($"Default Height: {DEFAULT_HEIGHT}" +
            $"\nDefault Weight: " {DEFAULT_WEIGHT}" + 
            $"\nDefault Name: {DEFAULT_NAME}" + 
            $"\nDefault Age: {DEFAULT_AGE}" + 
            $"\nDefault Weapon Damage: {Warrior.DEFAULT_SWORD_WEAPON.Damage}");
    }
}
public class EntryPoint
{
    Warrior firstWarrior = new Warrior();
    Warrior.GetDefaultValues(firstWarrior);
}
```

## Staic Class (Singleton Design Pattern) and What You Can Do With It

- We can have a normal class that is fully `static`
- `static` classes cannot have instances/objects
- `static` classes are used for something which has only one instance
- `static` classes are used without instantiating them
- `static` classes can only have static members, ie only `static` fields, `static` properties and `static` members
- `static` classes can have constructors, but they are very rarely used because ingeneral you are already giving values to your fields outside the constructors
- `Console` class which we use all the time is a static class as we use it's methods without instantiating the class
- `static` class in C# is singleton class

```C#
public static class Tools
{
    public static void ColorfulWriteLine(string text, ConsoleColor color)
    {
        Console.ForegroundColor = color;
        Console.WriteLine(text);
        Console.ResetColor();
    }
}

public class EntryPoint
{
    Warrior firstWarrior = new Warrior();
    Tools.ColorfulWriteLine(firstWarrior.ID.ToString(), ConsoleColor.DarkBlue);
    Tools.ColorfulWriteLine(firstWarrior.ID.ToString(), ConsoleColor.Red);
    Tools.ColorfulWriteLine(firstWarrior.ID.ToString(), ConsoleColor.Green);
}
```

## Enumerations

- Enumeration is just a way to find a set of values which limit the input of a user
- When you choose enumeration for a given input you are basically saying you can either use this or that
- Enumerations are generally stored in a folder, Enumeration files are also class files .cs extension
- `ConsoleColor` is an enumeration (enum System.ConsoleColor) which has predefined set of colors which we can use for console

```C#
// Create a folder Enumeartions and add a new class Faction.cs inside that folder
namespace Enumerations
{
    public enum Faction
    {
        Default,
        GoodGuy,
        BadGuy
    }
}
```

```C#
using Enumerations;

public class Warrior
{

    // ...
    private Faction faction;

    public Faction Faction 
    {
        get
        {
            return = this.faction;
        }
        private set
        {
            this.faction = value;
        }
    }

    // ...

    public Warrior(int height, int weight, int name, Faction faction)
    {
        this.Height = height;
        this.Weight = weight;
        this.Name = Name;
        this.Faction = faction;
        this.Age = 18;
        this.SwordWeapon = new Swrod();

        if (this.Faction == Faction.GoodGuy) 
        {
            this.HealthPoints = 120;
        }
        else if (this.Faction == Faction.BadGuy)
        {
            this.HealthPoints = 100;
        }
    }

}


public class EntryPoint
{
    Warrior firstWarrior = new Warrior(150, 50, "Groot", Faction.GoodGuy);
    Console.WriteLine(firstWarrior.HealthPoints);
}
```
