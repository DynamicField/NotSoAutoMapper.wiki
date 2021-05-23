First, install the [`NotSoAutoMapper` package](https://www.nuget.org/packages/NotSoAutoMapper/) from NuGet.

## Creating our first mapper

Let's assume that we have two simple classes, one entity, and one DTO:

```cs
public class Person
{
    public int Id { get; set; }

    public string FirstName { get; set; }
    public string LastName { get; set; }

    public long SocialSecurityNumber { get; set; }
}

public class PersonDto
{
    public int Id { get; set; }

    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```
Here, the `PersonDto` class is there to avoid giving a person's `SocialSecurityNumber` (that would be really unfortunate if we accidentally gave someone's social security number!).
 
But, we need a way to create a `PersonDto` from an actual `Person`. That's where `Mapper<TInput, TResult>` comes in!
```cs
var personDtoMapper = new Mapper<Person, PersonDto>(x => new PersonDto
{
    Id = x.Id,
    FirstName = x.FirstName,
    LastName = x.LastName
});
```
The code is pretty straight forward, it's a mapper that takes a `Person` and gives a `PersonDto`, using the `new PersonDto { ... }` expression (it can also be later used in `IQueryable<T>`!).

Let's actually try to use it:
```cs
var somePerson = new Person
{
    Id = 1,
    FirstName = "John",
    LastName = "Doe",
    SocialSecurityNumber = 999_99_9999
};
PersonDto somePersonDto = personDtoMapper.Map(somePerson); // Here happens the magic!
Console.WriteLine($"This person with the ID {somePersonDto.Id} is named {somePersonDto.FirstName} {somePersonDto.LastName}");
```
This code prints `This person with the ID 1 is named John Doe`, awesome!

Though that's a bit... simple, a simple method/static expression would do the same, let's use some more interesting stuff!

## Using `Mapper.Include`

Let's make our data models more complex, now there is a **`Cat`** and a **`CatDto`**, our `Person` now has a `Cat` of type `Cat` (meow! 🐱), and and our `PersonDto` will also have a `Cat`, of type `CatDto`:

```cs
public class Cat
{
    public int Id { get; set; }

    public string Name { get; set; }

    public int CutenessLevel { get; set; }

    public int WeightInGrams { get; set; }
}

public class CatDto
{
    public int Id { get; set; }

    public string Name { get; set; }

    public int CutenessLevel { get; set; }
}

public class Person
{
    // Other properties from the previous example...
    public Cat Cat { get; set; }
}
public class PersonDto
{
    // Other properties from the previous example...
    public CatDto Cat { get; set; }
}
```
This time, we don't want to give the `Cat`'s `WeightInGrams`, why? Privacy, maybe.

Anyway, let's create a mapper for `Cat` -> `CatDto`.
```cs
var catDtoMapper = new Mapper<Cat,CatDto>(x => new CatDto
{
    Id = x.Id,
    Name = x.Name,
    CutenessLevel = x.CutenessLevel
});
```

Now, that's where it gets interesting, inside our `personDtoMapper`, when mapping `Person.Cat` to `PersonDto.Cat`, instead of copy pasting the expression, just use `Mapper.Include(x.Cat, catDtoMapper)`!
```cs
var personDtoMapper = new Mapper<Person, PersonDto>(x => new PersonDto
{
    Id = x.Id,
    FirstName = x.FirstName,
    LastName = x.LastName,
    Cat = Mapper.Include(x.Cat, catDtoMapper) // Here goes even more magic!
});
```

Let's add a cat to our person, and find out if it works!
```cs
var somePerson = new Person
{
    // Other properties from the previous example...
    Cat = new Cat
    {
        Id = 1,
        CutenessLevel = 9999,
        Name = "Felix",
        WeightInGrams = 4180
    }
};
PersonDto somePersonDto = personDtoMapper.Map(somePerson);
Console.WriteLine($"This person has a cute cat of ID {somePersonDto.Cat.Id} named {somePersonDto.Cat.Name}, " +
                  $"whose cuteness level is {somePersonDto.Cat.CutenessLevel}!");
```

This prints: `This person has a cute cat of ID 1 named Felix, whose cuteness level is 9999!`.

**Congratulations!** You learned the basics of NotSoAutoMapper!

## Going even further
If you want to know more about NotSoAutoMapper's features, take a look at the [[Merging expressions]] page.