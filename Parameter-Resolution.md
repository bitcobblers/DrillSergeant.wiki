# Introduction

When executing a behavior `DrillSergeant` will keep track of two state variable:

1. Context -- A mutable bag of properties that can be used to cache state between steps.
2. Input -- An immutable bag of properties that holds the input parameters for the current test.

Internally these are stored as an `IDictionary<string, object?>` and are automatically converted if necessary.

# `dynamic` by Default

By default, both context and input are treated as dynamics.  This eliminates the need to add generic types to the `Behavior` instance or define types ahead of time for tracking this data.

When using the GWT extensions, a number of overloads are provided that take `dynamic` for either parameter.  This allows the developer to write things like this:

```CSharp
Given("My Step", context => context.Value = "some value")
```

The downside to this approach however is there are no safeguards to ensure that `context.Value` stored the _expected_ type.  Nor to prevent typos (e.g., `context.value = "some value"`).

For situations where this is needed, `DrillSergeant` allows you to opt into type safety.

For example lets say context is defined ahead of time as:
```CSharp
public class Context
{
    public string Value { get; set; }
}
```

Now, the step can be modified as such:
```CSharp
Given<Context>("My Step", context => context.Value = "some value") // Intellisense checks this automatically.
Given<Context>("My Step", context => context.value = "some value") // Intellisense catches this as a compilation error.
```

This is useful when defining a common context that's used between many steps but not tied to any specific behavior.

Note: Type safety is opt-in for either (or both) context and input.

## Technical Details
Internally, when `DrillSergeant` resolves the parameters for a step call it checks to see if either `input` or `context` are defined as custom (i.e. not `object`) types.  If it detects this it will automatically instantiate a new instance of the type and attempt to map the public writable properties of it over.  At the end of execution, any changes that are to the parameter are reflected back to the originals.

Keep in mind:
* A copy of the input is always passed to the handler and is never reflected back.  Attempts to update the input in a step will be lost in the next step.
* A new instance of the converted type is created for every step and is _NOT_ reused between steps.
* When reflecting back, all `public` instance properties are queried, not just the ones that were modified in the step.
* Currently only classes with parameterless constructors are supported.  There are plans to add support for C# `record` types.
* Because state is stored in a type-less dictionary.  There's nothing stopping two steps assigning different types of data to the same property.

## Caveats With `dynamic`

Another thing to keep in mind when using `dynamic` is that it is not possible to call extension methods against them since the CLR has no way to differentiate between an instance method and an extension method.  This is a limitation of the CLR itself and not `DrillSergeant`.  When using 3rd party assertion libraries (e.g. `Shouldly` or `FluentAssertions`) you will need to cast any `dynamic`s to a type-safe object first.  Alternatively you can use the built-in assertion library in xunit since it does not rely on extension methods.

For example (using `Shouldly`):

```CSharp
public void Then(dynamic context, Input input)
{
    // Works!
    ((int)context.Result).ShouldBe(input.Expected);

    // throws Microsoft.CSharp.RuntimeBinder.RuntimeBinderException : 'int' does not contain a definition for 'ShouldBe'
    context.Result.ShouldBe(input.Expected); 
}
```