## Content
* [Examples: _**attribute**_](#examples-attribute)
* [Examples: _**count**_](#examples-count)
* [Examples: _**disabled**_](#examples-disabled)

## Examples: _attribute_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/
* https://gravitymvctestapplication.azurewebsites.net/UiControls

### _Example no. 1_
Assert that ```class``` attribute of an element _**equals**_ ```nav-link text-dark```.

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
    Argument = "{{$ --attribute --eq:nav-link text-dark}}",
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
Assert that ```class``` attribute of an element _**not equals**_ ```btn-default btn```.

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
Assert that ```class``` attribute of an element _**match**_ ```^btn btn-default$```.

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
Assert that ```class``` attribute of an element _**not match**_ ```^btn-default btn$```.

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
Assert that ```number``` attribute of an element is _**greater than**_ ```1```.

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
    Argument = "{{$ --attribute --gt:1}}",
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
Assert that ```number``` attribute of an element is _**lower than**_ ```1```.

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
    Argument = "{{$ --attribute --lt:1}}",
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
Assert that ```number``` attribute of an element is _**greater or equal**_ ```1```.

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
    Argument = "{{$ --attribute --ge:1}}",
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
Assert that ```number``` attribute of an element is _**lower or equal**_ ```1```.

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
    Argument = "{{$ --attribute --le:1}}",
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
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/course

Assert that ```//tbody/tr``` elements count _**equals**_ ```7```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --eq:7}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Rhino Literal_
```
assert {{$ --count --eq:7}} on {//tbody/tr}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --count --eq:7}}",
    ElementToActOn = "//tbody/tr"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --eq:7}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --eq:7}}",
    elementToActOn: "//tbody/tr"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --eq:7}}")
        .setElementToActOn("//tbody/tr");
```

***

### _Example no. 2_
Assert that ```//tbody/tr``` elements count _**not equals**_ ```10```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --ne:10}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Rhino Literal_
```
assert {{$ --count --ne:10}} on {//tbody/tr}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --count --ne:10}}",
    ElementToActOn = "//tbody/tr"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --ne:10}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --ne:10}}",
    elementToActOn: "//tbody/tr"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --ne:10}}")
        .setElementToActOn("//tbody/tr");
```

***

### _Example no. 3_
Assert that ```//tbody/tr``` elements count _**match**_ ```^\d{1}$```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --match:^\\d{1}$}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Rhino Literal_
```
assert {{$ --count --match:^\d{1}$}} on {//tbody/tr}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --count --match:^\\d{1}$}}",
    ElementToActOn = "//tbody/tr"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --match:^\\d{1}$}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --match:^\\d{1}$}}",
    elementToActOn: "//tbody/tr"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --match:^\\d{1}$}}")
        .setElementToActOn("//tbody/tr");
```

***

### _Example no. 4_
Assert that ```//tbody/tr``` elements count _**not match**_ ```^1\d+$```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --not_match:^1\\d+$}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Rhino Literal_
```
assert {{$ --count --not_match:^1\d+$}} on {//tbody/tr}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --count --not_match:^1\\d+$}}",
    ElementToActOn = "//tbody/tr"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --not_match:^1\\d+$}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --not_match:^1\\d+$}}",
    elementToActOn: "//tbody/tr"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --not_match:^1\\d+$}}")
        .setElementToActOn("//tbody/tr");
```

***

### _Example no. 5_
Assert that ```//tbody/tr``` elements count is _**greater than**_ ```1```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --gt:1}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Rhino Literal_
```
assert {{$ --count --gt:1}} on {//tbody/tr}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --count --gt:1}}",
    ElementToActOn = "//tbody/tr"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --gt:1}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --gt:1}}",
    elementToActOn: "//tbody/tr"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --gt:1}}")
        .setElementToActOn("//tbody/tr");
```

***

### _Example no. 6_
Assert that ```//tbody/tr``` elements count is _**lower than**_ ```10```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --lt:10}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Rhino Literal_
```
assert {{$ --count --lt:10}} on {//tbody/tr}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --count --lt:10}}",
    ElementToActOn = "//tbody/tr"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --lt:10}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --lt:10}}",
    elementToActOn: "//tbody/tr"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --lt:10}}")
        .setElementToActOn("//tbody/tr");
```

***

### _Example no. 7_
Assert that ```//tbody/tr``` elements count is _**greater or equal**_ ```1```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --ge:1}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Rhino Literal_
```
assert {{$ --count --ge:1}} on {//tbody/tr}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --count --ge:1}}",
    ElementToActOn = "//tbody/tr"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --ge:1}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --ge:1}}",
    elementToActOn: "//tbody/tr"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --ge:1}}")
        .setElementToActOn("//tbody/tr");
```

***

### _Example no. 8_
Assert that ```//tbody/tr``` elements count is _**lower or equal**_ ```[10]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --count --le:10}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Rhino Literal_
```
assert {{$ --count --le:1}} on {//tbody/tr}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --count --le:10}}",
    ElementToActOn = "//tbody/tr"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --count --le:10}}",
    "elementToActOn": "//tbody/tr"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --count --le:10}}",
    elementToActOn: "//tbody/tr"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --count --le:10}}")
        .setElementToActOn("//tbody/tr");
```

## Examples: _disabled_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Assert that ```<input id="input_disabled">``` element is ```disabled```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --disabled}}",
    "elementToActOn": "input_disabled",
    "locator": "Id"
}
```

#### _Rhino Literal_
```
assert {{$ --disabled}} on {input_disabled} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "{{$ --disabled}}",
    ElementToActOn = "input_disabled",
    Locator = LocatorType.Id
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --disabled}}",
    "elementToActOn": "input_disabled",
    "locator": "Id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --disabled}}",
    elementToActOn: "input_disabled",
    locator: "Id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --disabled}}")
        .setElementToActOn("input_disabled")
        .setLocator("Id")
```