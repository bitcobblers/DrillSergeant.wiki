# Introduction

DrillSergeant loosely follows the Gherkin syntax for writing behavior tests.  The following lists common keywords and their DrillSergeant equivalent.

## Feature
### Equivalent: Regular class.
### Example:
```CSharp
public class MyFeature
{
    // Define behaviors here...
}
```

## Rule
### Equivalent: Subclass
### Example
```CSharp
public class MyFeature
{
    public class MyRule : MyFeature
    {
        // Define behaviors.
    }
}
```

## Example (Scenario)
### Equivalent: `[Behavior]`
### Example:
```CSharp
[Behavior]
public void MyBehavior()
{
    var input = new { };
    BehaviorBuilder.New(input);
}
```

## Given/When/Then Steps
### Equivalent: Predefined steps in the `GWT` namespace.
### Example:
```CSharp
BehaviorBuilder.New()
    .Given("Step 1", (c,i) => {})
    .When("Step 2", (c,i) => {})
    .Then("Step 3", (c,i) => {});
```

## Background
### Equivalent: Behavior builder method `Background()`.
### Example:
```CSharp
public Behavior SetupBehavior => new Behavior();

[Behavior]
public void MyBehavior()
{
    var input = new {};

    BehaviorBuilder.New(input)
        .Background(SetupBehavior)
        .Given("Step1", () => {})
        .When("Step2", () => {})
        .Then("Step3", () => {});
}
```

## Scenario Outline/Scenario Template
### Equivalent: Any attribute compatible with `[Theory]`/`[TestCaseSource]` data.
### Example:
```CSharp
[Behavior]
[InlineData(1,2)]
[InlineData(2,3)]
public void MyBehavior(int a, int b)
{
    var input = new
    {
        A = a,
        B = b
    };

    BehaviorBuilder.New(input);
}
```
