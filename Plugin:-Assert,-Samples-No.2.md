## Content
* [Examples: _**driver**_](#examples-driver)
* [Examples: _**enabled**_](#examples-enabled)
* [Examples: _**hidden**_](#examples-hidden)
* [Examples: _**not_exists**_](#examples-not_exists)

## Examples: _driver_
### _Example no. 1_
Assert that ```[IWebDriver.FullName]``` _**equals**_ ```[OpenQA.Selenium.Chrome.ChromeDriver]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --eq:OpenQA.Selenium.Chrome.ChromeDriver}}");
```

***

### _Example no. 2_
Assert that ```[IWebDriver.FullName]``` _**not equals**_ ```[OpenQA.Selenium.Chrome.ChromeDriver]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --ne:OpenQA.Selenium.Chrome.ChromeDriver}}");
```

***

### _Example no. 3_
Assert that ```[IWebDriver.FullName]``` _**match**_ ```[ChromeDriver]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --match:ChromeDriver}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --match:ChromeDriver}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --match:ChromeDriver}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --match:ChromeDriver}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --match:ChromeDriver}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --ChromeDriver}}")
```

***

### _Example no. 4_
Assert that ```[IWebDriver.FullName]``` _**not match***_ ```[ChromeDriver]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --not_match:ChromeDriver}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --not_match:ChromeDriver}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --not_match:ChromeDriver}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --not_match:ChromeDriver}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --not_match:ChromeDriver}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --not_match:ChromeDriver}}");
```

***

### _Example no. 5_
Assert that ```[IWebDriver.FullName]``` is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --gt:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --gt:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --gt:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --gt:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --gt:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --gt:1}}");
```

***

### _Example no. 6_
Assert that ```[IWebDriver.FullName]``` is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --lt:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --lt:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --lt:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --lt:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --lt:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --lt:1}}");
```

***

### _Example no. 7_
Assert that ```[IWebDriver.FullName]``` is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --ge:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --ge:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --ge:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --ge:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --ge:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --ge:1}}");
```

***

### _Example no. 8_
Assert that ```[IWebDriver.FullName]``` is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --le:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --le:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --le:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --le:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --le:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --le:1}}");
```

## Examples: _enabled_
### _Example no. 1_
Assert that ```<input>``` element is ```[enabled]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --enabled}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --enabled}} on {{//form/div[6]/input}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --enabled}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --enabled}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --enabled}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --enabled}}")
        .setElementToActOn("//form/div[6]/input");
```

## Examples: _exists_
### _Example no. 1_
Assert that ```<input>``` element is ```[exists]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --exists}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --exists}} on {{//form/div[6]/input}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --exists}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --exists}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --exists}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --exists}}")
        .setElementToActOn("//form/div[6]/input");
```

## Examples: _hidden_
### _Example no. 1_
Assert that ```<input>``` element is ```[hidden]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --hidden}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --hidden}} on {{//form/div[6]/input}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --hidden}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --hidden}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --hidden}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --hidden}}")
        .setElementToActOn("//form/div[6]/input");
```

## Examples: _not_exists_
### _Example no. 1_
Assert that ```<input>``` element is ```[not_exists]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --not_exists}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --not_exists}} on {{//form/div[6]/input}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --not_exists}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --not_exists}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --not_exists}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --not_exists}}")
        .setElementToActOn("//form/div[6]/input");
```