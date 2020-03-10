## Description
Moves the mouse to the specified element. This action will trigger [mouseover] event.

## Scope
**Web**, **Mobile Web**, **Mobile Native** or any other Web Driver implementation which implements _**Actions**_.

## Properties
| Property             | Description                                           |
|----------------------|-------------------------------------------------------|
| _**elementToActOn**_ | The locator value by which the element will be found. |
| _**locator**_        | The locator type by which the element will be found.  |

## W3C Web Driver Protocol
[https://www.w3.org/TR/webdriver/#actions](https://www.w3.org/TR/webdriver/#actions)

## Examples
### _Example no. 1_
Moves the mouse to the specified element.

#### _Action Rule (JSON)_
```js
{
    "actionType": "MoveToElement",
    "elementToActOn": "//tr[1]/td[6]/a[1]"
}
```

#### _Rhino Literal_
```
move to element on {//tr[1]/td[6]/a[1]}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.MoveToElement,
    ElementToActOn = "//tr[1]/td[6]/a[1]"
};

// option no.2
var actionRule = new
{
    ActionType = "MoveToElement",
    ElementToActOn = "//tr[1]/td[6]/a[1]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "MoveToElement",
    "elementToActOn": "//tr[1]/td[6]/a[1]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "MoveToElement",
    elementToActOn: "//tr[1]/td[6]/a[1]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("MoveToElement")
        .setElementToActOn("//tr[1]/td[6]/a[1]");
```