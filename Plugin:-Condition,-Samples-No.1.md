## Content
* [Examples: _**attribute**_](#examples-attribute)
* [Examples: _**count**_](#examples-count)
* [Examples: _**disabled**_](#examples-disabled)

## Examples: _attribute_
### _Example no. 1_
Executes nested actions if ```[class]``` attribute of an element _**equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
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