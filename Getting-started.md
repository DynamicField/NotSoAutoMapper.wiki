# Getting started

First, install the [`HandmadeMapper` package](https://www.nuget.org/packages/HandmadeMapper/) from NuGet.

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
var mapper = new Mapper<Person, PersonDto>(x => new PersonDto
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
PersonDto somePersonDto = mapper.Map(somePerson); // Here happens the magic!
Console.WriteLine($"This person with the ID {somePersonDto.Id} is named {somePersonDto.FirstName} {somePersonDto.LastName}");
```
This code prints `This person with the ID 1 is named John Doe`, awesome!

Though that's a bit... simple, a simple method/static expression would do the same, let's use some more interesting stuff!

## Using `Mapper.Include`