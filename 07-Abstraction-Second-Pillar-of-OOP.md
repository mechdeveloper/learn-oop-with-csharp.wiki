# Abstraction - Second Pillar of Object Oriented Programming

- Main purpose of abstraction is to reduce complexity of your code
- Focus on relevant features for your problem
- Abstraction means hide irrelevant information from client and show only necessary details
- Abstraction is achieved by using __Abstract Classes__ or __Interfaces__ or Both, They are used to define a set of fields/properties/methods that are needed to implement specific behaviour
- __Abstract Classes__ and __Interfaces__ are basically skeletons of a class,  the blueprint by using which you will create that class
- If we have Character interface it will force us to implement Height, Weight, Age and Name - all the properties of your Character class and make it non-optional
- __Abstract Classes__ and __Interfaces__ don't have to fully define a class, it can simply be a feature that a class needs to possess

## Interfaces - The Skeleton of a Class

- `interfaces` provide only the signature for a class, they can either have signature for entire class or only a small portion of functionlality which class needs to be able to perform
- Naming Convention for `interfaces` they must always start with Caps __I__ and what it makes the class capable to do. Interface provides the what part and implementing class provides the how part

Create a new folder `Interafaces` add a new file `ICalculator.cs`

```C#
namespace Interfaces
{
    public interface ICalculator
    {
        void Addition(int firstNumber, int secondNumber);
    }
}
```

- `interface` members cannot have a definition, only the signature of what implmenting class should have.
- `interface` cannot implement its own properties or methods
- `interface` members cannot have access modifiers

- Implement the `interface`
- `interface` only provides us signature (the what part) and definiton is upto us we need to decide the how part, different classes can implement same interface definition differently

```C#
namespace Characters.Warrirors
{
    public class Warrior : Character, ICalculator
    {
        // ...
        // implementing ICalculator interface
        // define the how
        public void Addition(int firstNumber, int secondNumber)
        {
            Console.WriteLine(firstNumber + secondNumber);
        }
    } 

}
```

- `interface` - another example
- `interface` can only have properties and method signatures in an interface. `interface` cannot have constructors, fields, statc, constants
- `interface` are pretty simple, absolutely no logic in them
- Note: you can implement as many `interface` as you want, but you can inherit only from one single class
- `interface` tells you what to do and you figure out how to do it while implementing it in a class

```C#
using Warrior

namespace Interfaces
{
    public interface ISpellcaster
    {
        int Mana { get; set }

        void CastSpell(Warrior warrior);
    }
}
```

```C#
using Warrior

namespace Characters.Spellcasters
{
    public class Mage : Character, Icalculator, ISpellcaster
    {
        // ...
        private Spell mySpell;

        public Spell MySpell
        {
            get
            {
                return this.mySpell;
            }

            set
            {
                this.mySpell = value;
            }
        }

        // implement ISpellcaster interface
        private int mana;
        
        public int Mana 
        { 
            get
            {
                return this.mana;
            } 
            set
            {
                this.mana = value
            } 
        }

        public Mage()
        {
            this.Mana = 100;
            this.MySpell = new Spell();
        }

        // implement ISpellcaster interface
        public void CastSpell(Warrior warrior)
        {
            Warrior.HealthPoints = warrior.HealthPoints - this.mySpell.Damage;
            this.mana = this.mana - this.mySpell.ManaCost;
        }
    }
}
```

## Abstract Classes and Difference with Interfaces

- `abstract` class also provides the signature that needs to be implemented (just like `interfaces`)
- `abstract` class can give empty signature of methods and properties just like with `interfaces` here they are called abstract methods and properties, but you can also have already implemented methods within the abstract class. You cannot have it both ways, an `abstract` class can partially implement its expected behaviour and leave the rest of implementation to the derived classes.
- `abstract` classes cann't have constructors so they cann't have instances.
- Both `abstract` classes and interfaces can implement other interfaces.
- for `abstract` classes, we have three options for the method implemented for an `interface`
  - implement the method forced by `interface`
  - implement and also leave the options for derived classes to change the implementation of that method by making it `virtual`
  - donot implement the method at all and leave it abstract
  - for `abstract` classes, we have three options for the method implemented for an `interface`
    - implement the method forced by `interface`

    ```C#
    namespace Characters
    {
        // abstract class
        public abstract class Character : ICalculator
        {
            public int Addition (int firstNumber, int secondNumber)
            {
                return firstNumber + secondNumber;
            }
        }
    }
    ```

    - implement and also leave the options for derived classes to change the implementation of that method by making it `virtual`

    ```C#
    namespace Characters
    {
        // abstract class
        public abstract class Character : ICalculator
        {
            public virtual void Addition (int firstNumber, int secondNumber)
            {
                return firstNumber + secondNumber;
            }
        }
    }
    ```

    - donot implement the method at all and leave it abstract
    - if we want to leave the implementation of a method in an abstract class entirely to the derived classes and you donot want to have any implementation of that method in abstract class we have to use the `abstract` keyword, and hence we cannot declare the method we can just have signature for `abstract` method. The derived class which are implementing the `abstract` method from base `abstract` class use `override` keyword

    ```C#
    namespace Characters
    {
        // abstract class
        public abstract class Character : ICalculator
        {
            // abstract method must be implemetned by all the classes that inherit from Character class
            public abstract int Addition (int firstNumber, int secondNumber);
        }
    }
    ```

    ```C#
    namespace Characters.Spellcasters
    {
        // abstract class
        public abstract class Mage : Character, ICalculator
        {
            // abstract method implemetation as Mage inherits from abstract class Character
            public override int Addition (int firstNumber, int secondNumber)
            {
                throw new NotImplementedException();
            }
        }
    }
    ```

- `abstract` classes also inherit other abstract classes

```C#
namespace Characters
{
    // abstract class
    public abstract class Character : ICalculator
    {
        // abstract method must be implemetned by all the classes that inherit from Character class
        public abstract int Addition (int firstNumber, int secondNumber);
    }
}
```

```C#
namespace Characters
{
    // abstract class inheriting from another abstract class
    public abstract class Melle : Character
    {

    }
}
```

```C#
namespace Characters.Warriors
{
    // Warrior is normal class which inherits from abstract class Melle (Note: Melle also inherits from Characters class)
    public class Warrior : Melle
    {

    }
}
```

- the only problem we can have is with constructors, `base` keyword can only look at the class that is one level above of your current class, so inorder to reuse the constructor of master base class, we also need to implement it in the base class above current class
