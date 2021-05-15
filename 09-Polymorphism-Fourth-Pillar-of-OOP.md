# Polymorphism - Fourth Pillar of Object Oriented Programming

- Polymorphism is ability of objects to behave like other objects

```C#
public class EntryPoint
{
    staic void Main()
    {
        // Normal Warrior Object
        Warrior firstWarrior = new Warrior()

        // Normal Mage Object
        Mage firstMage = new Mage()

        // Instantiating a class with a different type
        // This is possible because of polymorphism
        // Warrior class inherits from Melee class and Melee class inherits from Character class
        // Warriors can act as Character
        Character secondWarrior = new Warrior();
        // With secondWarrior object we cannot see Warrior specific methods or properties
        // If we invoke methods with secondWarrior object and if the method has different implementation within Warrior class  
        // then Warrior class implementation of method will be invoked
        secondWarrior.Move(5);
        // So we only have access to methods that are in the base type class (in this case Character class)
        // but if any of the properties or methods which have different implementation in Warrior class then that implementation will be executed

        // Polymorphism lets you create collections of different types in a single collection 
        // If we create a list of characters then we can put both mage and warrior inside the list of characters

        List<Character> theCharacters = new List<Character>();
        theCharacters.Add(firstWarrior);
        theCharacters.Add(firstMage);

    }
} 
```

- Another example of advantage of polymorphism

```C#
public interface ISpellcaster
{
    // ...
    // void CastSpell(Warrior warrior); // This will only allow to cast spell on warrior
    void CastSpell(Chatacter character); // Using Character (base type) will target anything that has base type of Character i.e. Warriors, Mages anything

}
```

## Different Classes in a Single Class Type Collection

- When we have character as base type we cannot access Warrior specific methods, but there are different ways to do it - easiest way is TypeCasting
- TypeCast Character Type to Warrior, this will force it to behave as a warrior and will give us access to the warrior methods that we want

```C#
public class EntryPoint
{
    staic void Main()
    {
        Warrior firstWarrior = new Warrior()
        Mage firstMage = new Mage()

        Character secondWarrior = new Warrior();
        secondWarrior.Move(5); // secondWarrior has access to methods and props of Character Type and will Invoke the Warrior implementation of Move if it exists
        
        // TypeCasting
        Warrior tempWarrior = (Warrior)secondWarrior; // tempWarrior after typecasting to Warrior type now has access to all the methods and properties of Warrior type

        List<Character> theCharacters = new List<Character>();
        theCharacters.Add(firstWarrior);
        theCharacters.Add(firstMage);

        // With lists we can have a different approach

        // First Approach with lists
        foreach (var character in theCharacters)
        {
            if (character.GetType().Name == "Warrior")
            {
                Warrior tempWarrior = (Warrior)character;   // This is Type Casting
                // now tempWarrior will have access to Warrior specific methods
            }
        }

        // Second Approach with lists 
        foreach (var character in theCharacters)
        {
            if (character is Warrior)
            {
                Warrior tempWarrior = character as Warrior; // this is also Type Casting
                // now tempWarrior will have access to Warrior specific methods
            }
        }
    }
} 
```

## Abstracting Collections to Generalize Methods

- Polymorphism allows us to have different types of classes in a single collection, its not just base classes that you can use to group them togeather as long as they have same base calls and they are implementing same interface they can be collected togeather, they need to have something in common.
- Even if base class is different but the objects of different types are implementing same interface this lets us group them togeather

```C#


public class EntryPoint
{
    staic void Main()
    {
        Warrior firstWarrior = new Warrior()
        Mage firstMage = new Mage()

        // You can have a list with Interface of its type
        List<ICalculator> calculators = new List<ICalculator>();

        // This will work only if objects type has ICalculator interface implementation
        // Otherwise it will throw error "Cannot convert from Mage to ICalculator"
        calculators.Add(firstWarrior);  
        calculators.Add(firstMage); 
    }
}
```

- there is an interface in C# called `IEnumerable` if an object implements this interface it means this object can be iterated upon. Collections implement it. This can help us implement methods which are more abstract.

## Final Qualtiy Code Guidelines

- You should always think and code in such way that you handle different cases, just like implementing `IEnumerable` instead of list or array as an argument for our method.
- Every class should explain exactly one object, if you have a class that handles both Warriors and Mages this will be a bad practice.
- Every method should do exactly one thing.
- Abstractions should not know about their derived classes, meaning if we have a method that deals with characters it should deal only with characters, there should not be if warrior do this and if mage do that, for these cases create sperate method for warriors and mage.
- __Cohesion__ - Classes and Methods should have exactly one single purpose. Tip: if you are having difficulty in naming your method then you might want to use method for more thatn one thing which is not a best practice.
- __Coupling__ - Relates to relationship b/w classes, there should be as little as possible relation b/w classes. Change in one class must not impact other classes. Coupling should be loose. There should be next to no coupling b/w classes. for example addition method returing int instead of Console.Writeline as Console.Writeline is a tight coupling of Console Class with our addition method.
