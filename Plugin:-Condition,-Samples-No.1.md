## Content
* [Examples: _**attribute**_](#examples-attribute)
* [Examples: _**count**_](#examples-count)
* [Examples: _**disabled**_](#examples-disabled)

## Examples: _attribute_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```class``` attribute of an element _**equals**_ ```btn btn-default```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --eq:btn btn-default}}",
    "elementToActOn": "SearchButton",
    "elementAttributeToActOn": "class",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --attribute --eq:btn btn-default}} on {SearchButton} from {class} using {id}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --attribute --eq:btn btn-default}}",
    ElementToActOn = "SearchButton",
    ElementAttributeToActOn = "class",
    Locator = LocatorType.Id,
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --eq:btn btn-default}}",
    "elementToActOn": "SearchButton",
    "elementAttributeToActOn": "class",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --eq:btn btn-default}}",
    elementToActOn: "SearchButton",
    elementAttributeToActOn: "class",
    locator: "Id"
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --eq:btn btn-default}}")
        .setElementToActOn("SearchButton")
        .setElementAttributeToActOn("class")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```class``` attribute of an element _**not equals**_ ```btn-default btn```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --ne:btn-default btn}}",
    "elementToActOn": "SearchButton",
    "elementAttributeToActOn": "class",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --attribute --ne:btn-default btn}} on {SearchButton} from {class} using {id}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --attribute --ne:btn-default btn}}",
    ElementToActOn = "SearchButton",
    ElementAttributeToActOn = "class",
    Locator = LocatorType.Id,
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --ne:btn-default btn}}",
    "elementToActOn": "SearchButton",
    "elementAttributeToActOn": "class",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --ne:btn-default btn}}",
    elementToActOn: "SearchButton",
    elementAttributeToActOn: "class",
    locator: "Id"
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --ne:btn-default btn}}")
        .setElementToActOn("SearchButton")
        .setElementAttributeToActOn("class")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 3_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```class``` attribute of an element _**match**_ ```^btn btn-default$```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --match:^btn btn-default$}}",
    "elementToActOn": "SearchButton",
    "elementAttributeToActOn": "class",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --attribute --match:^btn btn-default$}} on {SearchButton} from {class} using {id}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --attribute --match:^btn btn-default$}}",
    ElementToActOn = "SearchButton",
    ElementAttributeToActOn = "class",
    Locator = LocatorType.Id,
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --match:^btn btn-default$}}",
    "elementToActOn": "SearchButton",
    "elementAttributeToActOn": "class",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --match:^btn btn-default$}}",
    elementToActOn: "SearchButton",
    elementAttributeToActOn: "class",
    locator: "Id"
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --match:^btn btn-default$}}")
        .setElementToActOn("SearchButton")
        .setElementAttributeToActOn("class")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 4_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```class``` attribute of an element _**not match**_ ```^btn-default btn$```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --not_match:^btn-default btn$}}",
    "elementToActOn": "SearchButton",
    "elementAttributeToActOn": "class",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --attribute --not_match:^btn-default btn$}} on {SearchButton} from {class} using {id}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --attribute --not_match:^btn-default btn$}}",
    ElementToActOn = "SearchButton",
    ElementAttributeToActOn = "class",
    Locator = LocatorType.Id,
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --not_match:^btn-default btn$}}",
    "elementToActOn": "SearchButton",
    "elementAttributeToActOn": "class",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --not_match:^btn-default btn$}}",
    elementToActOn: "SearchButton",
    elementAttributeToActOn: "class",
    locator: "Id"
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --not_match:^btn-default btn$}}")
        .setElementToActOn("SearchButton")
        .setElementAttributeToActOn("class")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 5_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```href``` attribute of an element filtered by ```\d+``` regular expression _**greater than**_ ```0```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --gt:0}}",
    "elementToActOn": "Edit",
    "elementAttributeToActOn": "href",
    "locator": "LinkText",
    "regularExpression": "\\d+"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --attribute --gt:0}} on {Edit} from {href} using {link text} filter {\d+}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --attribute --gt:0}}",
    ElementToActOn = "Edit",
    ElementAttributeToActOn = "href",
    Locator = LocatorType.LinkText,
    RegularExpression = "\\d+",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --gt:0}}",
    "elementToActOn": "Edit",
    "elementAttributeToActOn": "href",
    "locator": "LinkText",
    "regularExpression": "\\d+"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --gt:0}}",
    elementToActOn: "Edit",
    elementAttributeToActOn: "href",
    locator: "LinkText",
    regularExpression: "\\d+"
    actions: [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --gt:0}}")
        .setElementToActOn("Edit")
        .setElementAttributeToActOn("href")
        .setLocator("LinkText")
        .setRegularExpression("\\d+")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 6_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```href``` attribute of an element filtered by ```\d+``` regular expression _**lower than**_ ```1000```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --lt:1000}}",
    "elementToActOn": "Edit",
    "elementAttributeToActOn": "href",
    "locator": "LinkText",
    "regularExpression": "\\d+"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --attribute --lt:1000}} on {Edit} from {href} using {link text} filter {\d+}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --attribute --lt:1000}}",
    ElementToActOn = "Edit",
    ElementAttributeToActOn = "href",
    Locator = LocatorType.LinkText,
    RegularExpression = "\\d+",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --lt:1000}}",
    "elementToActOn": "Edit",
    "elementAttributeToActOn": "href",
    "locator": "LinkText",
    "regularExpression": "\\d+"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --lt:1000}}",
    elementToActOn: "Edit",
    elementAttributeToActOn: "href",
    locator: "LinkText",
    regularExpression: "\\d+"
    actions: [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --lt:1000}}")
        .setElementToActOn("Edit")
        .setElementAttributeToActOn("href")
        .setLocator("LinkText")
        .setRegularExpression("\\d+")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 7_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```href``` attribute of an element filtered by ```\d+``` regular expression _**greater or equal**_ ```0```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --ge:0}}",
    "elementToActOn": "Edit",
    "elementAttributeToActOn": "href",
    "locator": "LinkText",
    "regularExpression": "\\d+"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --attribute --ge:0}} on {Edit} from {href} using {link text} filter {\d+}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --attribute --ge:0}}",
    ElementToActOn = "Edit",
    ElementAttributeToActOn = "href",
    Locator = LocatorType.LinkText,
    RegularExpression = "\\d+",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --ge:0}}",
    "elementToActOn": "Edit",
    "elementAttributeToActOn": "href",
    "locator": "LinkText",
    "regularExpression": "\\d+"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --ge:0}}",
    elementToActOn: "Edit",
    elementAttributeToActOn: "href",
    locator: "LinkText",
    regularExpression: "\\d+"
    actions: [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --ge:0}}")
        .setElementToActOn("Edit")
        .setElementAttributeToActOn("href")
        .setLocator("LinkText")
        .setRegularExpression("\\d+")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 8_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```href``` attribute of an element filtered by ```\d+``` regular expression _**lower or equal**_ ```1```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --le:1}}",
    "elementToActOn": "Edit",
    "elementAttributeToActOn": "href",
    "locator": "LinkText",
    "regularExpression": "\\d+"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --attribute --le:1}} on {Edit} from {href} using {link text} filter {\d+}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --attribute --le:1}}",
    ElementToActOn = "Edit",
    ElementAttributeToActOn = "href",
    Locator = LocatorType.LinkText,
    RegularExpression = "\\d+",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --le:1}}",
    "elementToActOn": "Edit",
    "elementAttributeToActOn": "href",
    "locator": "LinkText",
    "regularExpression": "\\d+"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --le:1}}",
    elementToActOn: "Edit",
    elementAttributeToActOn: "href",
    locator: "LinkText",
    regularExpression: "\\d+"
    actions: [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --le:1}}")
        .setElementToActOn("Edit")
        .setElementAttributeToActOn("href")
        .setLocator("LinkText")
        .setRegularExpression("\\d+")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

## Examples: _count_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```//tr[./td[@id]]``` elements count _**equals**_ ```3```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --eq:3}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --count --eq:3}} on {//tr[./td[@id]]}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --count --eq:3}}",
    ElementToActOn = "//tr[./td[@id]]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --eq:3}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --eq:3}}",
    elementToActOn: "//tr[./td[@id]]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --eq:3}}")
        .setElementToActOn("//tr[./td[@id]]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```//tr[./td[@id]]``` elements count _**not equals**_ ```1```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --ne:1}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --count --ne:1}} on {//tr[./td[@id]]}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --count --ne:1}}",
    ElementToActOn = "//tr[./td[@id]]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --ne:1}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --ne:1}}",
    elementToActOn: "//tr[./td[@id]]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --ne:1}}")
        .setElementToActOn("//tr[./td[@id]]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 3_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```//tr[./td[@id]]``` elements count _**match**_ ```\d{1}```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --match:\\d{1}}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --count --match:\d{1}}} on {//tr[./td[@id]]}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --count --match:\\d{1}}}",
    ElementToActOn = "//tr[./td[@id]]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --match:\\d{1}}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --match:\\d{1}}}",
    elementToActOn: "//tr[./td[@id]]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --match:\\d{1}}}")
        .setElementToActOn("//tr[./td[@id]]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 4_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```//tr[./td[@id]]``` elements count _**not match**_ ```\d{2}```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --not_match:\\d{2}}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --count --not_match:\d{2}}} on {//tr[./td[@id]]}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --count --not_match:\\d{2}}}",
    ElementToActOn = "//tr[./td[@id]]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --not_match:\\d{2}}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --not_match:\\d{2}}}",
    elementToActOn: "//tr[./td[@id]]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --not_match:\\d{2}}}")
        .setElementToActOn("//tr[./td[@id]]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 5_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```//tr[./td[@id]]``` elements count _**greater than**_ ```1```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --gt:1}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --count --gt:1}} on {//tr[./td[@id]]}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --count --gt:1}}",
    ElementToActOn = "//tr[./td[@id]]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --gt:1}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --gt:1}}",
    elementToActOn: "//tr[./td[@id]]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --gt:1}}")
        .setElementToActOn("//tr[./td[@id]]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 6_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```//tr[./td[@id]]``` elements count _**lower than**_ ```1000```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --lt:1000}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --count --lt:1000}} on {//tr[./td[@id]]}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --count --lt:1000}}",
    ElementToActOn = "//tr[./td[@id]]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --lt:1000}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --lt:1000}}",
    elementToActOn: "//tr[./td[@id]]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --lt:1000}}")
        .setElementToActOn("//tr[./td[@id]]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 7_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```//tr[./td[@id]]``` elements count _**greater or equal**_ ```1```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --ge:1}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --count --ge:1}} on {//tr[./td[@id]]}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --count --ge:1}}",
    ElementToActOn = "//tr[./td[@id]]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --ge:1}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --ge:1}}",
    elementToActOn: "//tr[./td[@id]]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --ge:1}}")
        .setElementToActOn("//tr[./td[@id]]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

***

### _Example no. 8_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```//tr[./td[@id]]``` elements count _**lower or equal**_ ```1000```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --count --le:1000}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --count --le:1000}} on {//tr[./td[@id]]}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --count --le:1000}}",
    ElementToActOn = "//tr[./td[@id]]",
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "Carson",
            ElementToActOn = "SearchString",
            Locator = LocatorType.Id,
        },
        new ActionRule
        {
            ActionType = CommonPlugins.Click,
            Argument = "foo bar",
            ElementToActOn = "SearchButton",
            Locator = LocatorType.Id,
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --le:1000}}",
    "elementToActOn": "//tr[./td[@id]]",
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "Carson",
            "elementToActOn": "SearchString",
            "locator": "Id"
        },
        {
            "actionType": "Click",
            "elementToActOn": "SearchButton",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --le:1000}}",
    elementToActOn: "//tr[./td[@id]]",
    actions: [
        {
            actionType: "SendKeys",
            argument: "Carson",
            elementToActOn: "SearchString",
            locator: "Id"
        },
        {
            actionType: "Click",
            elementToActOn: "SearchButton",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --le:1000}}")
        .setElementToActOn("//tr[./td[@id]]")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton"))
                    .setLocator("Id");
```

## Examples: _disabled_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Executes nested actions if ```<input id="input_disabled">``` element is ```disabled```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --disabled}}",
    "elementToActOn": "input_disabled",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "20",
            "elementToActOn": "number_of_alerts",
            "locator": "Id"
        }
    ]
}
```

#### _Rhino Literal_
```
condition {{$ --disabled}} on {input_disabled} using {id}
    > type {20} into {number_of_alerts} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --disabled}}",
    ElementToActOn = "input_disabled",
    Locator = LocatorType.Id,
    Actions = new[]
    {
        new ActionRule
        {
            ActionType = CommonPlugins.SendKeys,
            Argument = "20",
            ElementToActOn = "number_of_alerts",
            Locator = LocatorType.Id
        }
    }
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --disabled}}",
    "elementToActOn": "input_disabled",
    "locator": "Id"
    "actions": [
        {
            "actionType": "SendKeys",
            "argument": "20",
            "elementToActOn": "number_of_alerts",
            "locator": "Id"
        }
    ]
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --disabled}}",
    elementToActOn: "input_disabled",
    locator: "Id"
    actions: [
        {
            actionType: "SendKeys",
            argument: "20",
            elementToActOn: "number_of_alerts",
            locator: "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --disabled}}")
        .setElementToActOn("input_disabled")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("20")
                    .setElementToActOn("number_of_alerts")
                    .setLocator("Id");
```