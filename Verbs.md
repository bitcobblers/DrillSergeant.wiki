# Introduction

In behavior testing it is common to categorize steps using `Given`/`When`/`Then` (GWT) convention.  For example:

```
Given I have 99 bottles of beer on the wall
When I take 1 down and pass it around
Then I now have 98 bottles of beer on the wall
```

Internally, `DrillSergeant` associates each step with a verb.  The core library does not assign any specific meaning to them however.  They are largely only used for reporting and handler lookups.  In fact, the only API call exposed directly by `Behavior` when it comes to adding steps is `AddStep(IStep)`.

In order to more closely align with Gherkin syntax a number of `Behavior` extensions can be found in the `DrillSergeant.GWT` namespace.  These extension methods allow the developer to chain `Given()`, `When()`, and `Then()` calls in the behavior and should be used instead of calling `AddStep()` directly.

Because `DrillSergeant` has no opinion on the verbs themselves it is possible to create steps with an entirely different set of verbs (e.g. Arrange/Act/Assert aka AAA).  It is also possible to mix different verbs within a single behavior.  For example:

```CSharp
new Behavior(input)
    .Given("Step1", () => {})
    .AddStep(new MyCustomStep())
    .Assert("Assertion Step", () => {});
```

# Handler Resolution

When executing an individual step, `DrillSergeant` needs to determine which method within the instance to invoke.  This is done by scanning it for all methods named after the verb (optional `Async`) and picking the match with the most parameters with `async` being preferred.  For example:

```CSharp
public class MyGivenStep : GivenStep
{
    // Loses -- All other overloads have more parameters.
    public void Given()
    {
    }

    // Loses -- Less parameters than the next two overloads.
    public void Given(dynamic context)
    {
    }

    // Loses -- Most parameters but async takes precedence.
    public void Given(dynamic context, dynamic input)
    {
    }

    // Wins -- Most parameters AND is async.
    public Task GivenAsync(dynamic context, dynamic input)
    {
        return Task.TaskCompleted;
    }
}
```

If `DrillSergeant` is unable to find any handlers matching the verb it will throw a `MissingVerbException`.  If it can't pick between two or more handlers it will throw an `AmbiguousVerbException`.

# Custom Verbs

DrillSergeant has two verb collections built-in:
* Given/When/Then/And/But (`DrillSergeant.GWT`)
* Arrange/Act/Assert (`DrillSergeant.AAA`)

To create a custom verb, derive a class from either `VerbStep` or `LambdaStep` and pass the desired verb into the constructor.

```CSharp
public class AssertStep : VerbStep
{
    public AssertStep()
    {
    }

    public AssertStep(string? name)
        : base(name)
    {
    }

    public override string Verb => "Assert";
}

public class AssertLambdaStep : LambdaStep
{
    public AssertStep()
    {
        SetVerb("Assert");
    }

    public AssertLambdaStep(string? name)
        : base(name)
    {
        SetVerb("Assert");
    }
}
```

Note: While it's possible to `override` the default implementation for `Verb` when deriving from `LambdaStep` it's best not to since it has it's own internal logic.