## Description
Saves a parameter under application parameters collection (key/value collection), which allows other actions to access and use the saved value. This action supports locators, elements, attributes, regular expressions and macros.

### Scope
**Web**, **Mobile Web**, **Mobile Native** or any other Web Driver implementation.

## Properties
| Property                    | Description                                           |
|-------------------------------|-------------------------------------------------------|
| _**argument**_                | Plugin conditions and additional information.         |
| _**elementAttributeToActOn**_ | The element attribute from which to extract information for action execution. If not specified, information will be taken from the element inner text.                       |
| _**elementToActOn**_          | The locator value by which the element will be found. |
| _**locator**_                 | The locator type by which the element will be found.  |
| _**regularExpression**_       |A pattern by which the extracted information will be evaluated. Returns the first match.|

## Command Line Arguments (CLI)
### _key_
Sets the [key] of the parameter. The [key] is the parameter name and will be used by other actions when calling this parameter.

### _value_
Sets the [value] of the parameter. If this argument is provided, this plugin will ignore any element based value, even if element information was provided.

## W3C Web Driver Protocol
_None_

## Examples
### _Example no. 1_
Save [//tr[1]/td[2]] inner text into [first_name] application parameter.

#### _Action Rule (JSON)_
```js
{
    "actionType": "RegisterParameter",
    "argument": "first_name",
    "elementToActOn": "//tr[1]/td[2]"
}
```

#### _Rhino Literal_
```click on {(//table//a)[1]}```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.RegisterParameter,
    Argument = "first_name",
    ElementToActOn = "//tr[1]/td[2]"
};

// option no.2
var actionRule = new
{
    ActionType = "RegisterParameter",
    Argument = "first_name",
    ElementToActOn = "//tr[1]/td[2]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "RegisterParameter",
    "argument": "first_name",
    "elementToActOn": "//tr[1]/td[2]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "RegisterParameter",
    argument: "first_name",
    elementToActOn: "(//table//a)[1]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("RegisterParameter")
        .setArgument("first_name")
        .setElementToActOn("(//table//a)[1]");
```