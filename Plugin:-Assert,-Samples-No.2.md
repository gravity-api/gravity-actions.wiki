## Content
* [Examples: _**driver**_](#examples-driver)
* [Examples: _**enabled**_](#examples-enabled)
* [Examples: _**hidden**_](#examples-hidden)
* [Examples: _**not_exists**_](#examples-not_exists)

## Examples: _driver_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/

Assert that ```IWebDriver.FullName``` _**equals**_ ```OpenQA.Selenium.Remote.RemoteWebDriver```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --eq:OpenQA.Selenium.Remote.RemoteWebDriver}}");
```

***

### _Example no. 2_
Assert that ```IWebDriver.FullName``` _**not equals**_ ```OpenQA.Selenium.Chrome.ChromeDriver```.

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
Assert that ```IWebDriver.FullName``` _**match**_ ```RemoteWebDriver```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --driver --match:RemoteWebDriver}}"
}
```

#### _Rhino Literal_
```
assert {{$ --driver --match:RemoteWebDriver}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --driver --match:RemoteWebDriver}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --driver --match:RemoteWebDriver}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --driver --match:RemoteWebDriver}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --driver --RemoteWebDriver}}")
```

***

### _Example no. 4_
Assert that ```IWebDriver.FullName``` _**not match**_ ```ChromeDriver```.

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

## Examples: _enabled_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Assert that ```<input id="input_enabled">``` element is ```[enabled]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --enabled}}",
    "elementToActOn": "input_enabled",
    "locator": "Id"
}
```

#### _Rhino Literal_
```
assert {{$ --enabled}} on {{input_enabled}} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --enabled}}",
    ElementToActOn = "input_enabled",
    Locator = LocatorType.Id
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --enabled}}",
    "elementToActOn": "input_enabled",
    "locator": "Id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --enabled}}",
    elementToActOn: "input_enabled",
    locator: "Id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --enabled}}")
        .setElementToActOn("input_enabled")
        .setLocator("Id");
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