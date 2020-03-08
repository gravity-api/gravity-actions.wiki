## Description
Allows a sub set of actions execution, based on a given condition. The sub set actions will be executed if the condition result is ```[true]```.


## Scope
**Web**, **Mobile Web**, **Mobile Native** or any other Web Driver implementation.


## Properties

| Property                      | Description                                           |
|-------------------------------|-------------------------------------------------------|
| _**actions**_                 | The sub set actions to execute when condition is met. |
| _**argument**_                | Plugin conditions and additional information.         |
| _**elementAttributeToActOn**_ | The element attribute from which to extract information for action execution. If not specified, information will be taken from the element inner text.|                       |
| _**elementToActOn**_          | The locator value by which the element will be found. |
| _**locator**_                 | The locator type by which the element will be found.  |
| _**regularExpression**_       |A pattern by which the extracted information will be evaluated. Returns the first match.|


## Command Line Arguments (CLI)
### _attribute_

Return ```[true]``` if the ```[ActionRule.ElementAttributeToActOn]``` value meets a condition. The text based conditions are case sensitive.

| Value           | Description                                                                                         |
|-----------------|-----------------------------------------------------------------------------------------------------|
| _**eq**_        | The attribute value and the provided value (expected) are equal.                                    |
| _**ne**_        | The attribute value and the provided value (expected) are not equal.                                |
| _**match**_     | The attribute value matches to ```[ActionRule.RegularExpression]``` property.                       |
| _**not_match**_ | The attribute value does not match to ```[ActionRule.RegularExpression]``` property.                |
| _**gt**_        | Applies for numbers only: The attribute value is greater than provided value (expected).            |
| _**lt**_        | Applies for numbers only: The attribute value is lower than provided value (expected).              |
| _**ge**_        | Applies for numbers only: The attribute value is greater or equal to the provided value (expected). |
| _**le**_        | Applies for numbers only: The attribute value is lower or equal to the provided value (expected).   |

### _count_

Return ```[true]``` if the ```[ActionRule.ElementToActOn]``` count (total elements found by the locator) meets a condition. The text based conditions are case sensitive.

| Value           | Description                                                                                      |
|-----------------|--------------------------------------------------------------------------------------------------|
| _**eq**_        | The actual count and the provided value (expected) are equal.                                    |
| _**ne**_        | The actual count and the provided value (expected) are not equal.                                |
| _**match**_     | The actual count matches to ```[ActionRule.RegularExpression]``` property.                       |
| _**not_match**_ | The actual count does not match to ```[ActionRule.RegularExpression]``` property.                |
| _**gt**_        | Applies for numbers only: The actual count is greater than provided value (expected).            |
| _**lt**_        | Applies for numbers only: The actual count is lower than provided value (expected).              |
| _**ge**_        | Applies for numbers only: The actual count is greater or equal to the provided value (expected). |
| _**le**_        | Applies for numbers only: The actual count is lower or equal to the provided value (expected).   |

### _disabled_

Return ```[true]``` if the element exists in the DOM and it is not enabled.

### _driver_

Return ```[true]``` if the ```[IWebDriver.FullName]``` value meets a condition. The text based conditions are case sensitive.

| Value           | Description                                                                                                |
|-----------------|------------------------------------------------------------------------------------------------------------|
| _**eq**_        | The driver full name value and the provided value (expected) are equal.                                    |
| _**ne**_        | The driver full name value and the provided value (expected) are not equal.                                |
| _**match**_     | The driver full name value matches to ```[ActionRule.RegularExpression]``` property.                       |
| _**not_match**_ | The driver full name value does not match to ```[ActionRule.RegularExpression]``` property.                |
| _**gt**_        | Applies for numbers only: The driver full name value is greater than provided value (expected).            |
| _**lt**_        | Applies for numbers only: The driver full name value is lower than provided value (expected).              |
| _**ge**_        | Applies for numbers only: The driver full name value is greater or equal to the provided value (expected). |
| _**le**_        | Applies for numbers only: The driver full name value is lower or equal to the provided value (expected).   |

### _enabled_

Return ```[true]``` if the element exists in the DOM and it is enabled.

### _exists_

Return ```[true]``` if the element exists in the DOM.

### _hidden_

Return ```[true]``` if the element exists in the DOM and it is not visible.

### _not_exists_

Return ```[true]``` if the element does not exists in the DOM.

### _selected_

Return ```[true]``` if the element exists in the DOM and it is selected.

### _stale_

Return ```[true]``` if the element is stale (element reference out dated or broken).

### _text_

Return ```[true]``` if the ```[ActionRule.ElementToActOn]``` inner text meets a condition. The text based conditions are case sensitive.

| Value           | Description                                                                                    |
|-----------------|------------------------------------------------------------------------------------------------|
| _**eq**_        | The text value and the provided value (expected) are equal.                                    |
| _**ne**_        | The text value and the provided value (expected) are not equal.                                |
| _**match**_     | The text value matches to ```[ActionRule.RegularExpression]``` property.                       |
| _**not_match**_ | The text value does not match to ```[ActionRule.RegularExpression]``` property.                |
| _**gt**_        | Applies for numbers only: The text value is greater than provided value (expected).            |
| _**lt**_        | Applies for numbers only: The text value is lower than provided value (expected).              |
| _**ge**_        | Applies for numbers only: The text value is greater or equal to the provided value (expected). |
| _**le**_        | Applies for numbers only: The text value is lower or equal to the provided value (expected).   |

### _title_

Return ```[true]``` if the ```[IWebDriver.Title]``` value meets a condition. The text based conditions are case sensitive.

| Value           | Description                                                                               |
|-----------------|-------------------------------------------------------------------------------------------|
| _**eq**_        | The title and the provided value (expected) are equal.                                    |
| _**ne**_        | The title and the provided value (expected) are not equal.                                |
| _**match**_     | The title matches to ```[ActionRule.RegularExpression]``` property.                       |
| _**not_match**_ | The title does not match to ```[ActionRule.RegularExpression]``` property.                |
| _**gt**_        | Applies for numbers only: The title is greater than provided value (expected).            |
| _**lt**_        | Applies for numbers only: The title is lower than provided value (expected).              |
| _**ge**_        | Applies for numbers only: The title is greater or equal to the provided value (expected). |
| _**le**_        | Applies for numbers only: The title is lower or equal to the provided value (expected).   |

### _url_

Return ```[true]``` if the ```[IWebDriver.Url]``` value meets a condition. The text based conditions are case sensitive.

| Value           | Description                                                                             |
|-----------------|-----------------------------------------------------------------------------------------|
| _**eq**_        | The URL and the provided value (expected) are equal.                                    |
| _**ne**_        | The URL and the provided value (expected) are not equal.                                |
| _**match**_     | The URL matches to ```[ActionRule.RegularExpression]``` property.                       |
| _**not_match**_ | The URL does not match to ```[ActionRule.RegularExpression]``` property.                |
| _**gt**_        | Applies for numbers only: The URL is greater than provided value (expected).            |
| _**lt**_        | Applies for numbers only: The URL is lower than provided value (expected).              |
| _**ge**_        | Applies for numbers only: The URL is greater or equal to the provided value (expected). |
| _**le**_        | Applies for numbers only: The URL is lower or equal to the provided value (expected).   |

### _visible_

Return ```[true]``` if the element is stale (element reference out dated or broken).

### _windows_count_

Return ```[true]``` if the ```[IWebDriver.WindowHandles]``` count (total open tabs/windows) meets a condition. The text based conditions are case sensitive.

| Value           | Description                                                                                      |
|-----------------|--------------------------------------------------------------------------------------------------|
| _**eq**_        | The actual count and the provided value (expected) are equal.                                    |
| _**ne**_        | The actual count and the provided value (expected) are not equal.                                |
| _**match**_     | The actual count matches to ```[ActionRule.RegularExpression]``` property.                       |
| _**not_match**_ | The actual count does not match to ```[ActionRule.RegularExpression]``` property.                |
| _**gt**_        | Applies for numbers only: The actual count is greater than provided value (expected).            |
| _**lt**_        | Applies for numbers only: The actual count is lower than provided value (expected).              |
| _**ge**_        | Applies for numbers only: The actual count is greater or equal to the provided value (expected). |
| _**le**_        | Applies for numbers only: The actual count is lower or equal to the provided value (expected).   |


## W3C Web Driver Protocol
_**None**_


## Examples: _attribute_
### _Example no. 1_
Executes nested actions if ```[class]``` attribute of an element _**equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --eq:active}}"
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --eq:active}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "class",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --eq:active}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --eq:active}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "class",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --eq:active}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("class")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 2_
Executes nested actions if ```[class]``` attribute of an element _**not equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --ne:active}}"
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --ne:active}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "class",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --ne:active}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --ne:active}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "class",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --ne:active}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("class")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 3_
Executes nested actions if ```[class]``` attribute of an element _**match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --match:^active$}}"
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --match:^active$}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "class",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --match:^active$}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --match:^active$}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "class",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --match:^active$}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("class")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 4_
Executes nested actions if ```[class]``` attribute of an element _**not match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --not_match:^active$}}"
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --not_match:^active$}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "class",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --not_match:^active$}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --not_match:^active$}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "class",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --not_match:^active$}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("class")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 5_
Executes nested actions if ```[id]``` attribute of an element is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --gt:1}}"
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --gt:1}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "id",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --gt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --gt:1}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "id",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --gt:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 6_
Executes nested actions if ```[id]``` attribute of an element is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --lt:1}}"
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --lt:1}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "id",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --lt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --lt:1}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "id",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --lt:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 7_
Executes nested actions if ```[id]``` attribute of an element is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --ge:1}}"
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --ge:1}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "id",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --ge:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --ge:1}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "id",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --ge:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 8_
Executes nested actions if ```[id]``` attribute of an element is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --le:1}}"
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --le:1}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "id",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --le:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --le:1}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "id",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --le:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _count_
### _Example no. 1_
Executes nested actions if ```[//form/div[6]/input]``` elements count _**equals**_ ``[0]``.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --eq:0}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --eq:0}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --eq:0}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --eq:0}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --eq:0}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 2_
Executes nested actions if ```[//form/div[6]/input]``` elements count _**not equals**_ ```[0]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --ne:0}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --ne:0}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --ne:0}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --ne:0}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --ne:0}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 3_
Executes nested actions if ```[//form/div[6]/input]``` elements count _**match**_ ```[1\\d+]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --match:1\\d+}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --match:1\\d+}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --match:1\\d+}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --match:1\\d+}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --match:1\\d+}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 4_
Executes nested actions if ```[//form/div[6]/input]``` elements count _**not match**_ ```[1\\d+]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --not_match:1\\d+}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --not_match:1\\d+}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --not_match:1\\d+}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --not_match:1\\d+}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --not_match:1\\d+}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 5_
Executes nested actions if ```[//form/div[6]/input]``` elements count is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --gt:1}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --gt:1}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --gt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --gt:1}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --gt:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 6_
Executes nested actions if ```[//form/div[6]/input]``` elements count is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --lt:1}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --lt:1}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --lt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --lt:1}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --lt:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 7_
Executes nested actions if ```[//form/div[6]/input]``` elements count is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --ge:1}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --ge:1}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --ge:1}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --ge:1}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --ge:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 8_
Executes nested actions if ```[//form/div[6]/input]``` elements count is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --le:1}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --le:1}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --le:1}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --le:1}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --le:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _disabled_
### _Example no. 1_
Executes nested actions if ```<input>``` element is ```[disabled]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --disabled}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --disabled}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --disabled}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --disabled}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --disabled}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _driver_
### _Example no. 1_
Executes nested actions if ```[IWebDriver.FullName]``` _**equals**_ ```[OpenQA.Selenium.Chrome.ChromeDriver]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 2_
Executes nested actions if ```[IWebDriver.FullName]``` _**not equals**_ ```[OpenQA.Selenium.Chrome.ChromeDriver]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 3_
Executes nested actions if ```[IWebDriver.FullName]``` _**match**_ ```[ChromeDriver]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --match:ChromeDriver}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --driver --match:ChromeDriver}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --driver --match:ChromeDriver}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --driver --match:ChromeDriver}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --driver --ChromeDriver}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 4_
Executes nested actions if ```[IWebDriver.FullName]``` _**not match***_ ```[ChromeDriver]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --not_match:ChromeDriver}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --driver --not_match:ChromeDriver}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --driver --not_match:ChromeDriver}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --driver --not_match:ChromeDriver}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --driver --not_match:ChromeDriver}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 5_
Executes nested actions if ```[IWebDriver.FullName]``` is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --gt:1}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --driver --gt:1}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --driver --gt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --driver --gt:1}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --driver --gt:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 6_
Executes nested actions if ```[IWebDriver.FullName]``` is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --lt:1}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --driver --lt:1}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --driver --lt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --driver --lt:1}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --driver --lt:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 7_
Executes nested actions if ```[IWebDriver.FullName]``` is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --ge:1}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --driver --ge:1}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --driver --ge:1}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --driver --ge:1}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --driver --ge:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 8_
Executes nested actions if ```[IWebDriver.FullName]``` is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --le:1}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --driver --le:1}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --driver --le:1}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --driver --le:1}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --driver --le:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _enabled_
### _Example no. 1_
Executes nested actions if ```<input>``` element is ```[enabled]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --enabled}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --enabled}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --enabled}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --enabled}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --enabled}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _exists_
### _Example no. 1_
Executes nested actions if ```<input>``` element is ```[exists]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --exists}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --exists}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --exists}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --exists}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --exists}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _hidden_
### _Example no. 1_
Executes nested actions if ```<input>``` element is ```[hidden]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --hidden}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --hidden}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --hidden}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --hidden}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --hidden}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _not_exists_
### _Example no. 1_
Executes nested actions if ```<input>``` element is ```[not_exists]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --not_exists}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --not_exists}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --not_exists}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --not_exists}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --not_exists}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _selected_
### _Example no. 1_
Executes nested actions if ```<input>``` element is ```[selected]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --selected}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --selected}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --selected}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --selected}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --not_exists}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```
## Examples: _stale_
### _Example no. 1_
Executes nested actions if ```<input>``` element is ```[stale]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --stale}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --stale}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --stale}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --stale}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --stale}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _text_
### _Example no. 1_
Executes nested actions if ```[//form/div[6]]``` inner text _**equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --text --eq:active}}"
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --text --eq:active}}",
    ElementToActOn = "//form/div[6]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --text --eq:active}}",
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --text --eq:active}}",
    elementToActOn: "//form/div[6]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --text --eq:active}}")
        .setElementToActOn("//form/div[6]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 2_
Executes nested actions if ```[//form/div[6]]``` inner text _**not equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --text --ne:active}}"
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --text --ne:active}}",
    ElementToActOn = "//form/div[6]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --text --ne:active}}",
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --text --ne:active}}",
    elementToActOn: "//form/div[6]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --text --ne:active}}")
        .setElementToActOn("//form/div[6]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 3_
Executes nested actions if ```[//form/div[6]]``` inner text _**matches**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --text --match:^active$}}"
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --text --match:^active$}}",
    ElementToActOn = "//form/div[6]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --text --match:^active$}}",
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --text --match:^active$}}",
    elementToActOn: "//form/div[6]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --text --match:^active$}}")
        .setElementToActOn("//form/div[6]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 4_
Executes nested actions if ```[//form/div[6]]``` inner text _**not match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --text --not_match:^active$}}"
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --text --not_match:^active$}}",
    ElementToActOn = "//form/div[6]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --text --not_match:^active$}}",
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --text --not_match:^active$}}",
    elementToActOn: "//form/div[6]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --text --not_match:^active$}}")
        .setElementToActOn("//form/div[6]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 5_
Executes nested actions if ```[//form/div[6]]``` inner text is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --text --gt:1}}"
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --text --gt:1}}",
    ElementToActOn = "//form/div[6]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --text --gt:1}}",
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --text --gt:1}}",
    elementToActOn: "//form/div[6]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --text --gt:1}}")
        .setElementToActOn("//form/div[6]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 6_
Executes nested actions if ```[//form/div[6]]``` inner text is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --text --lt:1}}"
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --text --lt:1}}",
    ElementToActOn = "//form/div[6]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --text --lt:1}}",
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --text --lt:1}}",
    elementToActOn: "//form/div[6]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --text --lt:1}}")
        .setElementToActOn("//form/div[6]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 7_
Executes nested actions if ```[//form/div[6]]``` inner text is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --text --ge:1}}"
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --text --ge:1}}",
    ElementToActOn = "//form/div[6]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --text --ge:1}}",
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --text --ge:1}}",
    elementToActOn: "//form/div[6]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --text --ge:1}}")
        .setElementToActOn("//form/div[6]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 8_
Executes nested actions if ```[//form/div[6]]``` inner text is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --text --le:1}}"
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --text --le:1}}",
    ElementToActOn = "//form/div[6]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --text --le:1}}",
    "elementToActOn": "//form/div[6]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --text --le:1}}",
    elementToActOn: "//form/div[6]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --text --le:1}}")
        .setElementToActOn("//form/div[6]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _title_
### _Example no. 1_
Executes nested actions if ```[IWebDriver.Title]``` _**equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --title --eq:active}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --title --eq:active}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --title --eq:active}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --title --eq:active}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --title --eq:active}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 2_
Executes nested actions if ```[IWebDriver.Title]``` _**not equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --title --ne:active}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --title --ne:active}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --title --ne:active}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --title --ne:active}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --title --ne:active}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 3_
Executes nested actions if ```[IWebDriver.Title]``` _**matches**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --title --match:^active$}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --title --match:^active$}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --title --match:^active$}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --title --match:^active$}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --title --match:^active$}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 4_
Executes nested actions if ```[IWebDriver.Title]``` _**not match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --title --not_match:^active$}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --title --not_match:^active$}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --title --not_match:^active$}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --title --not_match:^active$}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --title --not_match:^active$}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 5_
Executes nested actions if ```[IWebDriver.Title]``` is _***greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --title --gt:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --title --gt:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --title --gt:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --title --gt:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --title --gt:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 6_
Executes nested actions if ```[IWebDriver.Title]``` is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --title --lt:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --title --lt:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --title --lt:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --title --lt:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --title --lt:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 7_
Executes nested actions if ```[IWebDriver.Title]``` is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --title --ge:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --title --ge:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --title --ge:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --title --ge:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --title --ge:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 8_
Executes nested actions if ```[IWebDriver.Title]``` is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --title --le:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --title --le:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --title --le:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --title --le:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --title --le:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _url_
### _Example no. 1_
Executes nested actions if ```[IWebDriver.Url]``` _**equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --url --eq:active}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --url --eq:active}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --url --eq:active}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --url --eq:active}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --url --eq:active}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 2_
Executes nested actions if ```[IWebDriver.Url]``` _**not equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --url --ne:active}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --url --ne:active}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --url --ne:active}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --url --ne:active}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --url --ne:active}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 3_
Executes nested actions if ```[IWebDriver.Url]``` _**matches**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --url --match:^active$}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --url --match:^active$}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --url --match:^active$}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --url --match:^active$}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --url --match:^active$}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 4_
Executes nested actions if ```[IWebDriver.Url]``` _**not match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --url --not_match:^active$}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --url --not_match:^active$}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --url --not_match:^active$}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --url --not_match:^active$}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --url --not_match:^active$}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 5_
Executes nested actions if ```[IWebDriver.Url]``` is _***greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --url --gt:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --url --gt:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --url --gt:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --url --gt:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --url --gt:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 6_
Executes nested actions if ```[IWebDriver.Url]``` is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --url --lt:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --url --lt:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --url --lt:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --url --lt:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --url --lt:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 7_
Executes nested actions if ```[IWebDriver.Url]``` is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --url --ge:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --url --ge:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --url --ge:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --url --ge:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --url --ge:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 8_
Executes nested actions if ```[IWebDriver.Title]``` is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --url --le:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --url --le:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --url --le:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --url --le:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --url --le:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _visible_
### _Example no. 1_
Executes nested actions if ```<input>``` element is ```[visible]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --visible}}"
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --visible}}",
    ElementToActOn = "//form/div[6]/input",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --visible}}",
    "elementToActOn": "//form/div[6]/input",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --visible}}",
    elementToActOn: "//form/div[6]/input",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --visible}}")
        .setElementToActOn("//form/div[6]/input")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

## Examples: _windows_count_
### _Example no. 1_
Executes nested actions if ```[IWebDriver.WindowHandles]``` count _**equals**_ ```[0]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --windows_count --eq:0}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --windows_count --eq:0}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --windows_count --eq:0}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --windows_count --eq:0}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --windows_count --eq:0}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 2_
Executes nested actions if ```[IWebDriver.WindowHandles]``` count _**not equals**_ ```[0]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --windows_count --ne:0}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --windows_count --ne:0}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --windows_count --ne:0}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --windows_count --ne:0}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --windows_count --ne:0}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 3_
Executes nested actions if ```[IWebDriver.WindowHandles]``` count _**matches**_ [1\\d+].

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --windows_count --match:1\\d+}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --windows_count --match:1\\d+}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --windows_count --match:1\\d+}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --windows_count --match:1\\d+}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --windows_count --match:1\\d+}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 4_
Executes nested actions if ```[IWebDriver.WindowHandles]``` count _**not match**_ ```[1\\d+]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --windows_count --not_match:1\\d+}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --windows_count --not_match:1\\d+}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --windows_count --not_match:1\\d+}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --windows_count --not_match:1\\d+}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --windows_count --not_match:1\\d+}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 5_
Executes nested actions if ```[IWebDriver.WindowHandles]``` count is _**greater than**_ [1].

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --windows_count --gt:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --windows_count --gt:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --windows_count --gt:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --windows_count --gt:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --windows_count --gt:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 6_
Executes nested actions if ```[IWebDriver.WindowHandles]``` count is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --windows_count --lt:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --windows_count --lt:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --windows_count --lt:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --windows_count --lt:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --windows_count --lt:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 7_
Executes nested actions if ```[IWebDriver.WindowHandles]``` count is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --windows_count --ge:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --windows_count --ge:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --windows_count --ge:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --windows_count --ge:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --windows_count --ge:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```

***

### _Example no. 8_
Executes nested actions if ```[IWebDriver.WindowHandles]``` count is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --windows_count --le:1}}"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
	    "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
	    "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --windows_count --le:1}}",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/input"
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "//form/div[6]/button"
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --windows_count --le:1}}",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "foo bar",
            "elementToActOn": "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --windows_count --le:1}}",
    actions: [
        {
            actionType: "SendKeys",
            argument: "foo bar",
            elementToActOn: "//form/div[6]/input"
        },
        {
            "actionType": "Click",
            "elementToActOn": "//form/div[6]/button"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --windows_count --le:1}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("foo bar")
                    .setElementToActOn("//form/div[6]/input"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("button"));
```