## Content
* [Examples: _**driver**_](#examples-driver)
* [Examples: _**enabled**_](#examples-enabled)
* [Examples: _**hidden**_](#examples-hidden)
* [Examples: _**not_exists**_](#examples-not_exists)

## Examples: _driver_
### _Example no. 1_
Executes nested actions if ```[IWebDriver.FullName]``` _**equals**_ ```[OpenQA.Selenium.Chrome.ChromeDriver]```.

#### _Action Rule (JSON)_
```js
{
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