## Description
Moves the mouse to the specified element. This action will trigger [mouseover] event.

### Scope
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

#### _Action Rule (JSON/Java Script)_
```javascript {
    "actionType": "MoveToElement",
    "elementToActOn": "//tr[1]/td[6]/a[1]"
}
```

#### _Rhino Literal_
```move to element on {//tr[1]/td[6]/a[1]}```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.MoveToElement,
    ElementToActOn = "//tr[1]/td[6]/a[1]"
}
```

#### _CSharp_
```python
action_rule = {
    "actionType": "MoveToElement",
    "elementToActOn": "//tr[1]/td[6]/a[1]"
}
```