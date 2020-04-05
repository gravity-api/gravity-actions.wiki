## Content
* [Examples: _**attribute**_](#examples-attribute)
* [Examples: _**count**_](#examples-count)
* [Examples: _**disabled**_](#examples-disabled)

## Examples: _attribute_
Can be tested on
* (https://gravitymvctestapplication.azurewebsites.net/)[https://gravitymvctestapplication.azurewebsites.net/]
* (https://gravitymvctestapplication.azurewebsites.net/)[https://gravitymvctestapplication.azurewebsites.net/UiControls/]

### _Example no. 1_
Assert that ```[class]``` attribute of an element _**equals**_ ```[nav-link text-dark]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --attribute --eq:nav-link text-dark}}",
    "elementToActOn": "ul > li:nth-child(1) > a",
    "locator": "CssSelector",
    "elementAttributeToActOn": "class"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --eq:btn btn-default}} from {class} on {ul > li:nth-child(1) > a} using {css selector}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --attribute --eq:nav-link text-dark}}",
    ElementToActOn = "ul > li:nth-child(1) > a",
    Locator: LocatorType.CssSelector,
    ElementAttributeToActOn = "class"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --attribute --eq:nav-link text-dark}}",
    "elementToActOn": "ul > li:nth-child(1) > a",
    "locator": "CssSelector",
    "elementAttributeToActOn": "class"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --attribute --eq:nav-link text-dark}}",
    elementToActOn: "ul > li:nth-child(1) > a",
    locator: "CssSelector",
    elementAttributeToActOn: "class"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --attribute --eq:nav-link text-dark}}")
        .setElementToActOn("ul > li:nth-child(1) > a")
        .setLocator("CssSelector")
        .setElementAttributeToActOn("class");
```

***

### _Example no. 2_
Assert that ```[class]``` attribute of an element _**not equals**_ ```[btn-default btn]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --attribute --ne:btn-default btn}}",
    "elementToActOn": "p:nth-child(3) > a",
    "locator": "CssSelector",
    "elementAttributeToActOn": "class"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --ne:btn btn-default}} from {class} on {ul > li:nth-child(1) > a} using {css selector}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --attribute --ne:btn-default btn}}",
    ElementToActOn = "p:nth-child(3) > a",
    Locator = LocatorType.CssSelector,
    ElementAttributeToActOn = "class"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument" = "{{$ --attribute --ne:btn-default btn}}",
    "elementToActOn": "p:nth-child(3) > a",
    "locator": "CssSelector",
    "elementAttributeToActOn": "class"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --attribute --ne:btn-default btn}}",
    elementToActOn: "p:nth-child(3) > a",
    locator: "CssSelector",
    elementAttributeToActOn: "class"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --attribute --ne:btn-default btn}}")
        .setElementToActOn("p:nth-child(3) > a")
        .setLocator("CssSelector")
        .setElementAttributeToActOn("class");
```

***

### _Example no. 3_
Assert that ```[class]``` attribute of an element _**match**_ ```[^btn btn-default$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --attribute --match:^btn btn-default$}}",
    "elementToActOn": "See the tutorial »",
    "locator": "LinkText",
    "elementAttributeToActOn": "class"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --match:^btn btn-default$}} from {class} on {See the tutorial »} using {link text}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --attribute --match:^btn btn-default$}}",
    ElementToActOn = "See the tutorial »",
    Locator = LocatorType.LinkText,
    ElementAttributeToActOn = "class"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --attribute --match:^btn btn-default$}}",
    "elementToActOn": "See the tutorial »",
    "locator": "LinkText",
    "elementAttributeToActOn": "class"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --attribute --match:^btn btn-default$}}",
    elementToActOn: "See the tutorial »",
    locator: "LinkText",
    elementAttributeToActOn: "class"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --attribute --match:^btn btn-default$}}")
        .setElementToActOn("See the tutorial »")
        .setLocator("LinkText")
        .setElementAttributeToActOn("class");
```

***

### _Example no. 4_
Assert that ```[class]``` attribute of an element _**not match**_ ```[^btn-default btn$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --attribute --not_match:^btn-default btn$}}",
    "elementToActOn": "See the tutorial »",
    "locator": "LinkText",
    "elementAttributeToActOn": "class"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --not_match:^btn-default btn$}} from {class} on {See the tutorial »} using {link text}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --attribute --not_match:^btn-default btn$}}",
    ElementToActOn = "See the tutorial »",
    Locator = LocatorType.LinkText,
    ElementAttributeToActOn = "class"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --attribute --not_match:^btn-default btn$}}",
    "elementToActOn": "See the tutorial »",
    "locator": "LinkText",
    "elementAttributeToActOn": "class"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --attribute --not_match:^btn-default btn$}}",
    elementToActOn: "See the tutorial »",
    locator: "LinkText",
    elementAttributeToActOn: "class"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --attribute --not_match:^btn-default btn$}}")
        .setElementToActOn("See the tutorial »")
        .setLocator("LinkText")
        .setElementAttributeToActOn("class");
```

***

### _Example no. 5_
Assert that ```[number]``` attribute of an element is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --attribute --gt:1}}",
    "elementToActOn": "#attribute_div",
    "locator": "CssSelector",
    "elementAttributeToActOn": "number"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --gt:1}} from {number} on {#attribute_div} using {css selector}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --attribute --gt:1}}",
    ElementToActOn = "#attribute_div",
    Locator = LocatorType.CssSelector,
    ElementAttributeToActOn = "number"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --attribute --gt:1}}",
    "elementToActOn": "#attribute_div",
    "locator": "CssSelector",
    "elementAttributeToActOn": "number"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --attribute --gt:1}}",
    elementToActOn: "#attribute_div",
    locator: "CssSelector",
    elementAttributeToActOn: "number"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --attribute --gt:1}}")
        .setElementToActOn("#attribute_div")
        .setLocator("CssSelector")
        .setElementAttributeToActOn("number");
```

***

### _Example no. 6_
Assert that ```[number]``` attribute of an element is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --attribute --lt:1}}",
    "elementToActOn": "#attribute_div",
    "locator": "CssSelector",
    "elementAttributeToActOn": "number"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --lt:1}} from {number} on {#attribute_div} using {css selector}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --attribute --lt:1}}",
    ElementToActOn = "#attribute_div",
    Locator = LocatorType.CssSelector,
    ElementAttributeToActOn = "number"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --attribute --lt:1}}",
    "elementToActOn": "#attribute_div",
    "locator": "CssSelector",
    "elementAttributeToActOn": "number"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --attribute --lt:1}}",
    elementToActOn: "#attribute_div",
    locator: "CssSelector",
    elementAttributeToActOn: "number"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --attribute --lt:1}}")
        .setElementToActOn("#attribute_div")
        .setLocator("CssSelector")
        .setElementAttributeToActOn("number");
```

***

### _Example no. 7_
Assert that ```[number]``` attribute of an element is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --attribute --ge:1}}",
    "elementToActOn": "#attribute_div",
    "locator": "CssSelector",
    "elementAttributeToActOn": "number"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --ge:1}} from {number} on {#attribute_div} using {css selector}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --attribute --ge:1}}",
    ElementToActOn = "#attribute_div",
    Locator = LocatorType.CssSelector,
    ElementAttributeToActOn = "number"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --attribute --ge:1}}",
    "elementToActOn": "#attribute_div",
    "locator": "CssSelector",
    "elementAttributeToActOn": "number"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --attribute --ge:1}}",
    elementToActOn: "#attribute_div",
    locator: "CssSelector",
    elementAttributeToActOn: "number"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --attribute --ge:1}}")
        .setElementToActOn("#attribute_div")
        .setLocator("CssSelector")
        .setElementAttributeToActOn("number");
```

***

### _Example no. 8_
Assert that ```[number]``` attribute of an element is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --attribute --le:1}}",
    "elementToActOn": "#attribute_div",
    "locator": "CssSelector",
    "elementAttributeToActOn": "number"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --le:1}} from {number} on {#attribute_div} using {css selector}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --attribute --le:1}}",
    ElementToActOn = "#attribute_div",
    Locator = LocatorType.CssSelector,
    ElementAttributeToActOn = "number"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --attribute --le:1}}",
    "elementToActOn": "#attribute_div",
    "locator": "CssSelector",
    "elementAttributeToActOn": "number"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --attribute --le:1}}",
    elementToActOn: "#attribute_div",
    locator: "CssSelector",
    elementAttributeToActOn: "number"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --attribute --le:1}}")
        .setElementToActOn("#attribute_div")
        .setLocator("CssSelector")
        .setElementAttributeToActOn("number");
```

## Examples: _count_
### _Example no. 1_
Assert that ```[//form/div[6]/input]``` elements count _**equals**_ ``[0]``.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --eq:0}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --count --eq:0}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --count --eq:0}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --eq:0}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --eq:0}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --eq:0}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 2_
Assert that ```[//form/div[6]/input]``` elements count _**not equals**_ ```[0]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --ne:0}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --count --ne:0}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --count --ne:0}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --ne:0}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --ne:0}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --ne:0}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 3_
Assert that ```[//form/div[6]/input]``` elements count _**match**_ ```[1\\d+]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --match:1\\d+}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --count --match:1\d+}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --count --match:1\\d+}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --match:1\\d+}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --match:1\\d+}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --match:1\\d+}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 4_
Assert that ```[//form/div[6]/input]``` elements count _**not match**_ ```[1\\d+]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --not_match:1\\d+}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --count --not_match:1\d+}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --count --not_match:1\\d+}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --not_match:1\\d+}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --not_match:1\\d+}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --not_match:1\\d+}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 5_
Assert that ```[//form/div[6]/input]``` elements count is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --gt:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --count --gt:1}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --count --gt:1}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --gt:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --gt:1}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --gt:1}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 6_
Assert that ```[//form/div[6]/input]``` elements count is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --lt:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --count --lt:1}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --count --lt:1}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --lt:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --lt:1}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --lt:1}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 7_
Assert that ```[//form/div[6]/input]``` elements count is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --ge:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --count --ge:1}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --count --ge:1}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --ge:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --ge:1}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --ge:1}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 8_
Assert that ```[//form/div[6]/input]``` elements count is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --le:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --count --le:1}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --count --le:1}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --le:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --le:1}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --le:1}}")
        .setElementToActOn("//form/div[6]/input");
```

## Examples: _disabled_
### _Example no. 1_
Assert that ```<input>``` element is ```[disabled]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --disabled}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --disabled}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --disabled}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --disabled}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --disabled}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --disabled}}")
        .setElementToActOn("//form/div[6]/input");
```