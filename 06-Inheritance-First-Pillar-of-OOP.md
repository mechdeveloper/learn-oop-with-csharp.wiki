# Four Pillars of Object Oriented Programming

1. Inheritance
2. Abstraction
3. Encapsulation
4. Polymorphism

- These four pillars give us basic and most important set of rules to write better and higher quality code.

## Inheritance - First Pillar of Object Oriented Programming

- Inheritance lets you reuse code that you already have in another class.
- Idea of inheritance is to have something like chain of classes that become more and more abstract the farther your go.

Create a folder called Characters and create Character class

```C#
namespace Characters
{
    public class Character
    {
        private int healthPoints;
        private int weight;
        private int age;

        public int HealthPoints { get; set; }
        public int Weight { get; set; }
        public int Age { get; set; }
    }
}
```

- Warrior class can inherit from Character Class
Create a sub folder inside Characters folder and create Warrior class

```C#
namespace Characters.Warriors
{
    public class Warrior : Character
    {
        // ...
    }
}
```

Create a new subfolder inside Characters folder called Spellcasters
Create a new class Mage.cs

```C#
namespace Characters.Spellcasters
{
    public class Mage : Character
    {
        // ...
    }
}
```

- Mage Class will inherit the properties of Character class

- Charcter class from which other classes are inheriting is called Base/Inherited class
- Classes that inherit Character class / Base class are called Derived class
- You can inherit only from one class, you cannot inherit from multiple classes

## Constructors in Inheriting Classes

- When a class inherits another base/inherited class it inherits all of its members, fields, properties and methods but it cannot inherit its constructors.
- You cannot inherit constructors but you can reuse them
- `base` keyword, when we use the `base` keyword, you will have access to constructor that is one level above that class
- if you have more than one constructors in derived class then you would need to have at least one parameter less constructor/default constructor in the base class

```C#
namespace Characters
{
    public class Character
    {
        // ...
        public Character()
        {

        }

        public Character(int healthPoints, int weight, int age)
        {
            this.HealthPoints = healthPoints;
            this.Weight = weight;
            this.Age = age;
        }
    }
}
```

```C#
namespace Characters.Warriors
{
    // ...
    public class Warrior : Character
    {
        // ...
        public Warrior(int healthPoints, int weight, int age)
            : base(healthPoints, weight, age)
        {

        }
    }
}
```

## Difference b/w base and this keyword

- `base` keyword gives you access to all non-private members of inherited class
- `base` keyword does exactly what `this` keyword does the only difference is `base` keyword must only be used for accessing members of base/inherited class and `this` keyword must only be used for accessing members of current class. This makes code more readable.
- `protected` access modifier is used to share members of a class b/w inherited and derieved classes, when we use `base` or `this` keyword we cannot access `private` members of base/inherited class.
- Note: We should not use `protected` access modifier for a field as fields are meant only for their own specific class.

```C#
namespace Characters.Warriors
{
    // ...
    public class Warrior : Character
    {
        private int height;
        public int Height {
            get
            {
                return this.height;
            }
            set
            {
                this.height = value;
            }
        }
        // ...
        public Warrior(int healthPoints, int height, int weight, int age)
            : base(healthPoints, weight, age)
        {
            base.HealthPoints = healthPoints;
            base.Weight = weight;
            base.Age = age;
            this.Height = height;
            this.WarriorSword = DEFAULT_SWORD_WEAPON;
        }
    }
}
```

## Virtual Methods and Properties

- Virtual Methods and Properties allow us to extend our code easily. Extending our code means reusing the existing code and adding additional functionality to it
- Virtual Methods on base class can be re-implemented in derived classes
- We can define a base method in base/inherited class that will apply for all derieved classes if they donot extend it.
- use `virtual` keyword to create a virtual method. use `override` keyword to extend the base class `virtual` method in derieved class.
- `override` methods can be implemeted in a totally different way
- simialry for `virtual` properties we can redefine the validation for a given property.

```C#
namespace Characters
{
    public class Character
    {
        // ...
        private int age;

        // virutal property in base class
        public virutal int Age
        {
            get
            {
                return this.age;
            }
            set
            {
                if (value >= 18 && value <=45)
                {
                    this.age = value;
                }
                else
                {
                    throw new ArgumentOutOfRangeException(string.Empty, "Please use age between 18 and 45 !!!");
                }
            }
        }

        public Character()
        {

        }

        public Character(int healthPoints, int weight, int age)
        {
            this.HealthPoints = healthPoints;
            this.Weight = weight;
            this.Age = age;
        }

        // virtual method on base class
        public virtual void Move(int pauseBetweenMovements)
        {
            for (int i=0; i<10; i++)
            {
                Console.WriteLine("I am moving");
                Thread.Sleep(pauseBetweenMovements);
            }
        }
    }
}
```

```C#
namespace Characters.Warriors
{
    // ...
    public class Warrior : Character
    {
        // ...
        public Warrior(int healthPoints, int weight, int age)
            : base(healthPoints, weight, age)
        {

        }

        // re-implementing virtual method in base class
        public override void Move(int pauseBetweenMovements)
        {
            base.Move(pauseBetweenMovements);
            Console.WriteLine("I Just Moved 10 Times. I am a Warrior !!!");
        }
    }
}
```

```C#
namespace Characters.SpellCasters
{
    // ...
    public class Mage : Character
    {
        // overriding virutal property of base class
        public override int Age
        {
            get
            {
                return base.age;
            }
            set
            {
                if (value >= 30 && value <= 60)
                {
                    base.age = value;
                }
                else
                {
                    throw new ArgumentOutOfRangeException(string.Empty, "Please use age between 30 and 60 !!!");
                }
            }
        }

        // ...
        // re-implementing virtual method in base class
        public override void Move(int pauseBetweenMovements)
        {
            base.Move(pauseBetweenMovements);
            Console.WriteLine("I Just Moved 10 Times. I am a Mage !!!");
        }
    }
}
```

```C#
public class EntryPoint
{
    Warrior firstWarrior = new Warrior();
    firstWarrior.Move();

    Mage firstMage = new Mage();
    firstMage.Move();
}
```

## Is-A and Has-A Relationships

- There are two basic rules that can help us structure inheriting classes and their properties much better. These rules are Is-A and Has-A relationships
- Is-A relationship helps with classes
- Has-A relationship helps with properties
- For example, Warrior Is-A Character so we have a class Character that can be inherited by Warrior, Mage Is-A Character, Hunter Is-A Character this is how we can use it to create a chain of inheritance, we can have another level of inheritance for exampl Mage Is-A SpellCaster and SpellCaster Is-A Character
- Has-A relationship - Character Has-A Health, Character Has-A Age, Character Has-A Name, Warrior Has-A Sword so these are possible properties for these classes
