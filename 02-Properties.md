# 02 Properties

## Fields and Properties

- Fields and properites connect.
- Properties wrap the field.
- Curley braces `{ }` envelop pieces of code. We can write code inside curley braces of properties.
- `get` and `set` can also have their own curley braces
- `get` will give us / return the value of Field behined the porperty.
- `set` will set / assign the value of Field behined the property.
- We use `value` keyword which is only available inside scope of property. `value` keyword is giving us the value of property itself
- `get` is read. `set` is write.

- Should you always use field to back properties ? No, but its a very good practice to create a matching backing fields for properties, regardless if you are going to use it or not.
- C# automatically creates a backing field for the properties those who donot have one.
- Properties hides fileds and protects them.

```C#
// Field
private int height;

// Property
public int Height
{
    get
    {
        return height;
    }

    set
    {
        height = value;
    }
}
```

- Properties hides fields and protects them.
- Properties can be, ReadOnly, WriteOnly and ReadWrite. This depends on accessors that we use in our properties.
- `get` and `set` are called accessors, as they control the way field is being accessed.
- `get` and `set` are like read and write.
- With `get` and `set` accessors we can read and write fields through the property.
- We are not required to have both of `get` and `set`, we can have `get` only or `set` only accessors for a property.
- To set a field readonly use only `get` accessor and we will not have a `set` accessor. This will prevent changing/setting value of a field through the property and this can only be done through external logic of class.
- Similarly we can have `set` only. This will prevent getting/reading the value of field through property.

We should always have propreties to wrap our fields. Now we want to be able to set the value of a field through property but we donot want other classes to be able to do this. Use access modifiers on `get` and `set` accessors of your properties. With `private set` accessor we can set the value of a field using property via a constructor inside class, but if we try to do this from outside of the class it will throw an error as the `set` accessor is inaccessible outside the class.

- This is how we can control the flow of information from and through the fields.

## Logic to Validate Properties

- We can also write code in `get` and `set` accessor blocks. We can write code to validate fields.
- Validation means incoming value should match the given set of cirteria.

```C#
// Field
private int age;

// Property
public int Age
{
    get
    {
        return age;
    }
    set
    {
        if (value >= 18 && value <= 45)
        {
            age = value;
        }
        else
        {
            System.Console.WriteLine("Slected age is not a proper age for warrior. Age must be b/w 18 and 45.");
        }
    }
}
```

## Exceptions in Object Oriented Programming

- Defensive programming - Style of programming defending your code against input that can cause unexpeted behavior.
- Whenever we have a code which has potential to throw an expception, we also need to catch that exception.
- First you throw the exception which interrupts the execution of your code if its not properly handled and second properly handling that exception.
- Decide what exception you are going to use which can most accurately explain the problem. In C# include the system namespace to use Exception.
- For age validation we can throw `ArgumentOutOfRangeException`.

```C#
// Field
private int age;

// Property
public int Age
{
    get
    {
        return age;
    }
    set
    {
        if (value >= 18 && value <= 45)
        {
            age = value;
        }
        else
        {
            throw new ArgumentOutOfRangeException(string.Empty, "Slected age is not a proper age for warrior. Age must be b/w 18 and 45.");
        }
    }
}
```

- In the cases where we know that we may get an exception, we have to try and handle it using `try` `catch` block.

```C#
try
{
    theGoodGuy.Age = 25;
    theBadGuy.Age = 15;
}
catch(ArgumentOutOfRangeException ex)
{
    Console.WriteLine(ex.Message);
}
```
