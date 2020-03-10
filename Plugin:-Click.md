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
Clicks the mouse on the specified element.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Click",
    "elementToActOn": "(//table//a)[1]"
}
```

#### _Rhino Literal_
```
click on {(//table//a)[1]}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Click,
    ElementToActOn = "(//table//a)[1]"
};

// option no.2
var actionRule = new
{
    ActionType = "Click",
    ElementToActOn = "(//table//a)[1]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Click",
    "elementToActOn": "(//table//a)[1]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Click",
    elementToActOn: "(//table//a)[1]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Click")
        .setElementToActOn("(//table//a)[1]");
```

***

### _Example no. 2_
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
Clicks the mouse on the specified element. If alert is present after that click, it will be dismissed and the click action repeats. The action repeats until no alert or until page load timeout reached.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Click",
    "argument": "{{$ --until:no_alert}}",
    "elementToActOn": "(//table//a)[1]"
}
```

#### _Rhino Literal_
```
click {{$ --until:no_alert}} on {(//table//a)[1]}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Click,
    Argument = "{{$ --until:no_alert}}",
    ElementToActOn = "(//table//a)[1]"
};

// option no.2
var actionRule = new
{
    ActionType = "Click",
    Argument = "{{$ --until:no_alert}}",
    ElementToActOn = "(//table//a)[1]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Click",
    "argument": "{{$ --until:no_alert}}",
    "elementToActOn": "(//table//a)[1]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "MoveToElement",
    argument: "{{$ --until:no_alert}}",
    elementToActOn: "(//table//a)[1]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Click")
        .setArgument("{{$ --until:no_alert}}")
        .setElementToActOn("(//table//a)[1]");
```