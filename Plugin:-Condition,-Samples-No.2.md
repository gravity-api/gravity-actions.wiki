## Content
* [Examples: _**driver**_](#examples-driver)
* [Examples: _**enabled**_](#examples-enabled)
* [Examples: _**hidden**_](#examples-hidden)
* [Examples: _**not_exists**_](#examples-not_exists)
* [Examples: _**not_selected**_](#examples-not_selected)

## Examples: _driver_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```IWebDriver.FullName``` _**equals**_ ```OpenQA.Selenium.Remote.RemoteWebDriver```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}",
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
condition {{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}",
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
    "argument": "{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}",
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
    argument: "{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}",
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
        .setArgument("{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton")
                    .setLocator("Id"));
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```IWebDriver.FullName``` _**not equals**_ ```not_a_driver```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --ne:not_a_driver}}",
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
condition {{$ --driver --ne:not_a_driver}}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --driver --ne:not_a_driver}}",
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
    "argument": "{{$ --driver --ne:not_a_driver}}",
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
    argument: "{{$ --driver --ne:not_a_driver}}",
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
        .setArgument("{{$ --driver --ne:not_a_driver}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton")
                    .setLocator("Id"));
```

***

### _Example no. 3_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```IWebDriver.FullName``` _**match**_ ```RemoteWebDriver```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --match:RemoteWebDriver}}",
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
condition {{$ --driver --match:RemoteWebDriver}}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --driver --match:RemoteWebDriver}}",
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
    "argument": "{{$ --driver --match:RemoteWebDriver}}",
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
    argument: "{{$ --driver --match:RemoteWebDriver}}",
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
        .setArgument("{{$ --driver --match:RemoteWebDriver}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton")
                    .setLocator("Id"));
```

***

### _Example no. 4_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/student

Executes nested actions if ```IWebDriver.FullName``` _**not match**_ ```not_a_driver```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --driver --not_match:not_a_driver}}",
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
condition {{$ --driver --not_match:not_a_driver}}
    > type {Carson} into {SearchString} using {id}
    > click on {SearchButton} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "{{$ --driver --not_match:not_a_driver}}",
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
    "argument": "{{$ --driver --not_match:not_a_driver}}",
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
    argument: "{{$ --driver --not_match:not_a_driver}}",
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
        .setArgument("{{$ --driver --not_match:not_a_driver}}")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("Carson")
                    .setElementToActOn("SearchString")
                    .setLocator("Id"),
            new ActionRule()
                    .setActionType("Click")
                    .setElementToActOn("SearchButton")
                    .setLocator("Id"));
```

## Examples: _enabled_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Executes nested actions if ```<input id="input_enabled">``` element is ```enabled```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --enabled}}",
    "elementToActOn": "input_enabled",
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
condition {{$ --enabled}} on {input_enabled} using {id}
    > type {20} into {number_of_alerts} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --enabled}}",
    ElementToActOn = "input_enabled",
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
    "argument": "{{$ --enabled}}",
    "elementToActOn": "input_enabled",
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
    argument: "{{$ --enabled}}",
    elementToActOn: "input_enabled",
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
        .setArgument("{{$ --enabled}}")
        .setElementToActOn("input_enabled")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("20")
                    .setElementToActOn("number_of_alerts")
                    .setLocator("Id"));
```

## Examples: _exists_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Executes nested actions if ```<input id="input_hidden">``` element is ```exists```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --exists}}",
    "elementToActOn": "input_hidden",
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
condition {{$ --exists}} on {input_hidden} using {id}
    > type {20} into {number_of_alerts} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --exists}}",
    ElementToActOn = "input_hidden",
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
    "argument": "{{$ --exists}}",
    "elementToActOn": "input_hidden",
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
    argument: "{{$ --exists}}",
    elementToActOn: "input_hidden",
    locator: "Id"
    actions: [
        {
            "actionType": "SendKeys",
            "argument": "20",
            "elementToActOn": "number_of_alerts",
            "locator": "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --exists}}")
        .setElementToActOn("input_hidden")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("20")
                    .setElementToActOn("number_of_alerts")
                    .setLocator("Id"));
```

## Examples: _hidden_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Executes nested actions if ```<input id="input_hidden">``` element is ```hidden```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --hidden}}",
    "elementToActOn": "input_hidden",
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
condition {{$ --hidden}} on {input_hidden} using {id}
    > type {20} into {number_of_alerts} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --hidden}}",
    ElementToActOn = "input_hidden",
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
    "argument": "{{$ --hidden}}",
    "elementToActOn": "input_hidden",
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
    argument: "{{$ --hidden}}",
    elementToActOn: "input_hidden",
    locator: "Id"
    actions: [
        {
            "actionType": "SendKeys",
            "argument": "20",
            "elementToActOn": "number_of_alerts",
            "locator": "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --hidden}}")
        .setElementToActOn("input_hidden")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("20")
                    .setElementToActOn("number_of_alerts")
                    .setLocator("Id"));
```

## Examples: _not_exists_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Executes nested actions if ```<input id="no_element">``` element is ```not exists```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --not_exists}}",
    "elementToActOn": "no_element",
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
condition {{$ --not_exists}} on {no_element} using {id}
    > type {20} into {number_of_alerts} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --not_exists}}",
    ElementToActOn = "no_element",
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
    "argument": "{{$ --not_exists}}",
    "elementToActOn": "no_element",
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
    argument: "{{$ --not_exists}}",
    elementToActOn: "no_element",
    locator: "Id"
    actions: [
        {
            "actionType": "SendKeys",
            "argument": "20",
            "elementToActOn": "number_of_alerts",
            "locator": "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --not_exists}}")
        .setElementToActOn("no_element")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("20")
                    .setElementToActOn("number_of_alerts")
                    .setLocator("Id"));
```

***

## Examples: _not_selected_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Executes nested actions if ```<input id="input_not_selected">``` element is ```not selected```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --not_selected}}",
    "elementToActOn": "input_not_selected",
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
condition {{$ --not_selected}} on {input_not_selected} using {id}
    > type {20} into {number_of_alerts} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --not_selected}}",
    ElementToActOn = "input_not_selected",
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
    "argument": "{{$ --not_selected}}",
    "elementToActOn": "input_not_selected",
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
    argument: "{{$ --not_selected}}",
    elementToActOn: "input_not_selected",
    locator: "Id"
    actions: [
        {
            "actionType": "SendKeys",
            "argument": "20",
            "elementToActOn": "number_of_alerts",
            "locator": "Id"
        }
    ]
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --not_selected}}")
        .setElementToActOn("input_not_selected")
        .setLocator("Id")
        .setActions(
            new ActionRule()
                    .setActionType("SendKeys")
                    .setArgument("20")
                    .setElementToActOn("number_of_alerts")
                    .setLocator("Id"));
```