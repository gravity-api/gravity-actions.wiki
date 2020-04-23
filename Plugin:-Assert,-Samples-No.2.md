## Content
* [Examples: _**driver**_](#examples-driver)
* [Examples: _**enabled**_](#examples-enabled)
* [Examples: _**hidden**_](#examples-hidden)
* [Examples: _**not_exists**_](#examples-not_exists)
* [Examples: _**not_selected**_](#examples-not_selected)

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

Assert that ```<input id="input_enabled">``` element is ```enabled```.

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
assert {{$ --enabled}} on {input_enabled} using {id}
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
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Assert that ```<input id="input_enabled">``` element is ```exists```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --exists}}",
    "elementToActOn": "input_enabled",
    "locator": "Id"
}
```

#### _Rhino Literal_
```
assert {{$ --exists}} on {input_enabled} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --exists}}",
    ElementToActOn = "input_enabled",
    Locator = LocatorType.Id
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --exists}}",
    "elementToActOn": "input_enabled",
    "locator": "Id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --exists}}",
    elementToActOn: "input_enabled",
    locator: "Id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --exists}}")
        .setElementToActOn("input_enabled")
        .setLocator("Id");
```

## Examples: _hidden_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Assert that ```<input id="input_hidden">``` element is ```hidden```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --hidden}}",
    "elementToActOn": "input_hidden",
    "locator": "Id"
}
```

#### _Rhino Literal_
```
assert {{$ --hidden}} on {input_hidden} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --hidden}}",
    ElementToActOn = "input_hidden",
    Locator = LocatorType.Id
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --hidden}}",
    "elementToActOn": "input_hidden",
    "locator": "Id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --hidden}}",
    elementToActOn: "input_hidden",
    locator: "Id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --hidden}}")
        .setElementToActOn("input_hidden")
        .setLocator("Id");
```

## Examples: _not_exists_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Assert that ```<input id="no_element">``` element is ```not exists```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --not_exists}}",
    "elementToActOn": "no_element",
    "locator": "Id"
}
```

#### _Rhino Literal_
```
assert {{$ --hidden}} on {{input_hidden}} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --not_exists}}",
    ElementToActOn = "no_element",
    Locator = LocatorType.Id
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --not_exists}}",
    "elementToActOn": "no_element",
    "locator": "Id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --not_exists}}",
    elementToActOn: "no_element",
    locator: "Id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --not_exists}}")
        .setElementToActOn("no_element")
        .setLocator("Id");
```

***

## Examples: _not_selected_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/UiControls

Assert that ```<input id="input_not_selected">``` element is ```not selected```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --not_selected}}",
    "elementToActOn": "input_not_selected",
    "locator": "Id"
}
```

#### _Rhino Literal_
```
assert {{$ --hidden}} on {{input_hidden}} using {id}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --not_selected}}",
    ElementToActOn = "input_not_selected",
    Locator = LocatorType.Id
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --not_selected}}",
    "elementToActOn": "input_not_selected",
    "locator": "Id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --not_selected}}",
    elementToActOn: "input_not_selected",
    locator: "Id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --not_selected}}")
        .setElementToActOn("input_not_selected")
        .setLocator("Id");
```