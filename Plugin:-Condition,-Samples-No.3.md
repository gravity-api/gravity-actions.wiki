## Content
* [Examples: _**selected**_](#examples-selected)
* [Examples: _**stale**_](#examples-stale)
* [Examples: _**text**_](#examples-text)
* [Examples: _**title**_](#examples-title)
* [Examples: _**url**_](#examples-url)
* [Examples: _**visible**_](#examples-visible)
* [Examples: _**windows_count**_](#examples-windows_count)


## Examples: _selected_
### _Example no. 1_
Executes nested actions if ```<input>``` element is ```[selected]```.

#### _Action Rule (JSON)_
```js
{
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