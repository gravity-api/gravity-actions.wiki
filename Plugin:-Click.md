## Description
Clicks the mouse at the last known mouse coordinates or on the specified element. If the click causes a new page to load, the Click method will attempt to block until the page has loaded.

## Scope
**Web**, **Mobile Web**, **Mobile Native** or any other Web Driver implementation which implements _**Click**_.

## Properties
| Property             | Description                                           |
|----------------------|-------------------------------------------------------|
| _**argument**_       | Plugin conditions and additional information.         |
| _**elementToActOn**_ | The locator value by which the element will be found. |
| _**locator**_        | The locator type by which the element will be found.  |

## Command Line Arguments (CLI)
### _until_
Repeats the click action until condition is met.
| Value          | Description                                                                           |
|----------------|---------------------------------------------------------------------------------------|
| _**no_alert**_ | If alert pops when clicking is performed, dismiss alert and repeat the click action.  |

## W3C Web Driver Protocol
[https://www.w3.org/TR/webdriver/#actions](https://www.w3.org/TR/webdriver/#actions)

## Examples
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Clicks the mouse on the specified element.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Click",
    "elementToActOn": "//a[.='Departments']"
}
```

#### _Rhino Literal_
```
click on {//a[.='Departments']}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Click,
    ElementToActOn = "//a[.='Departments']"
};

// option no.2
var actionRule = new
{
    ActionType = "Click",
    ElementToActOn = "//a[.='Departments']"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Click",
    "elementToActOn": "//a[.='Departments']"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Click",
    elementToActOn: "//a[.='Departments']"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Click")
        .setElementToActOn("//a[.='Departments']");
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Clicks the mouse at the last known mouse coordinates.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Click"
}
```

#### _Rhino Literal_
```
click
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Click
};

// option no.2
var actionRule = new
{
    ActionType = "Click"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Click"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Click"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule().setActionType("Click");
```

***

### _Example no. 3_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Clicks the mouse on the specified element. If alert is present after that click, it will be dismissed and the click action repeats. The action repeats until no alert or until page load timeout reached.

> This is a _**Web**_ only action (not for native). This action is currently not supported by the following:
> 1. iOS + Safari
> 2. Internet Explorer 11

#### _Action Rule (JSON)_
```js
{
    "actionType": "Click",
    "argument": "{{$ --until:no_alert}}",
    "elementToActOn": "pop_alert",
    "locator": "Id"
}
```

#### _Rhino Literal_
```
click {{$ --until:no_alert}} on {pop_alert} using {id}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Click,
    Argument = "{{$ --until:no_alert}}",
    ElementToActOn = "pop_alert",
    Locator = LocatorType.Id
};

// option no.2
var actionRule = new
{
    ActionType = "Click",
    Argument = "{{$ --until:no_alert}}",
    ElementToActOn = "pop_alert",
    Locator = "Id"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Click",
    "argument": "{{$ --until:no_alert}}",
    "elementToActOn": "pop_alert",
    "locator": "Id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Click",
    argument: "{{$ --until:no_alert}}",
    elementToActOn: "pop_alert",
    locator: "Id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Click")
        .setArgument("{{$ --until:no_alert}}")
        .setElementToActOn("pop_alert")
        .setLocator("Id");
```