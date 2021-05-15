# 03 Constructors

## `this` keyword, when and why to use it

- `this` keyword gives you access to all the members of class that you are currently working in.
- its main purpose is to distinguish between objects that have same name for example an argument in the constructor can be named `height` and there can also be a field in the class named `height`, in this case we can use `this` keyword in front of the field.
- It is absolutey necessary to use `this` when we have conflicting names just like we have in case of constructor with same argument name as the field of the class. Use beyond that is optional but recommended.
- `this` is most commonly used in constructor or method, where we can have fields and incoming arguments with the same names.
- You can optionally use `this` whenever you are referring to member of the class, irrespective if member of class has a conflicting name with other variables. but it is recommended to use `this` whenever you are referring to the member of the class (fields, properties, methods etc).

```C#
public class Warrior 
{
    private int height;

    public Warrior(int height)
    {
        // C# gets confused here as height is also a field and height is also an argument passed in the constructor
        // height = height; 
        // To correct use `this` keyword in front of field 
        this.height = height;
    }
}
```

## Multiple Constructors in a single class

- A class can have more than one constructors
- You must have empty default constructor always. If you donot create default constructor C# has invisible default constructor for your class. default constructor allows you to create instance of the class an object (without initial values).

```C#
// ...

public class Warrrior
{
    // Default Constructor takes no arguments not necessary to write this as C# will always have an invisible default constructor
    public Warrior()
    {

    }

    public Warrior(int height, int weight)
    {

    }

    public Warrior(int height, int weight, int name)
    {

    }
}
```

## Constructor Chaining (Reusing Constructors)

```C#
// ...

public class Warrrior
{
    public Warrior()
        : this(170, 70)
    {

    }

    public Warrior(int height, int weight)
        : this(height, weight, "Young Warrior")
    {

    }

    public Warrior(int height, int weight, int name)
    {
        this.Height = height;
        this.Weight = weight;
        this.Name = Name;
        this.Age = 18;
        this.SwordWeapon = new Swrod();
    }
}
```

## Generating Automated Constructors

- select all the properties which you want to be in constructor and click ctrl + Enter.
