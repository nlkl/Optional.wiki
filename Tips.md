# Tips and suggested practices

This page will contain tips and best practices for using Optional.

## Naming conventions

## Methods

When it comes to methods, I use either of the following two conventions: 

1. Don't name methods in a special way.
2. Prefix methods with `Try`.

I normally prefer the first one, but the second one aligns nicely with the conventions used in `F#`, and very explicitly tells a user that it might not be possible to return a value. _The most important thing is to keep your own APIs consistently named!_

Examples:

```csharp
// Regular method names
public Option<string> FindTitle(Book book);
public Option<Employee> GetEmployee(int employeeId);
public Option<Document> ParseDocument(string document);

// Prefixing with try
public Option<string> TryFindTitle(Book book);
public Option<Employee> TryGetEmployee(int employeeId);
public Option<Document> TryParseDocument(string document);
```
### Variables and properties

## Working with optional

### Retrieving values

### Composition of optional values

## Designing with Optional

### Creating more explicit data

### Composing APIs


