## Content
* [Examples: _**selected**_](#examples-selected)
* [Examples: _**stale**_](#examples-stale)
* [Examples: _**text**_](#examples-text)
* [Examples: _**title**_](#examples-title)
* [Examples: _**url**_](#examples-url)
* [Examples: _**visible**_](#examples-visible)
* [Examples: _**windows_count**_](#examples-windows_count)


## Examples: _selected_
### _Example no. 1_
Assert that ```<input>``` element is ```[selected]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --selected}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --selected}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --selected}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --selected}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --selected}}",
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
## Examples: _stale_
### _Example no. 1_
Assert that ```<input>``` element is ```[stale]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --stale}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --stale}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --stale}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --stale}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --stale}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --stale}}")
        .setElementToActOn("//form/div[6]/input");
```

## Examples: _text_
### _Example no. 1_
Assert that ```[//form/div[6]]``` inner text _**equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --text --eq:active}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Rhino Literal_
```
assert {{$ --text --eq:active}} on {//form/div[6]}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --text --eq:active}}",
    ElementToActOn = "//form/div[6]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --text --eq:active}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --text --eq:active}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --text --eq:active}}")
        .setElementToActOn("//form/div[6]");
```

***

### _Example no. 2_
Assert that ```[//form/div[6]]``` inner text _**not equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --text --ne:active}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Rhino Literal_
```
assert {{$ --text --ne:active}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --text --ne:active}}",
    ElementToActOn = "//form/div[6]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --text --ne:active}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --text --ne:active}}",
    elementToActOn: "//form/div[6]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --text --ne:active}}")
        .setElementToActOn("//form/div[6]");
```

***

### _Example no. 3_
Assert that ```[//form/div[6]]``` inner text _**matches**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --text --match:^active$}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Rhino Literal_
```
assert {{$ --text --match:active}} on {//form/div[6]}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --text --match:^active$}}",
    ElementToActOn = "//form/div[6]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --text --match:^active$}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --text --match:^active$}}",
    elementToActOn: "//form/div[6]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --text --match:^active$}}")
        .setElementToActOn("//form/div[6]");
```

***

### _Example no. 4_
Assert that ```[//form/div[6]]``` inner text _**not match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --text --not_match:^active$}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Rhino Literal_
```
assert {{$ --text --not_match:active}} on {//form/div[6]}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --text --not_match:^active$}}",
    ElementToActOn = "//form/div[6]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --text --not_match:^active$}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --text --not_match:^active$}}",
    elementToActOn: "//form/div[6]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --text --not_match:^active$}}")
        .setElementToActOn("//form/div[6]");
```

***

### _Example no. 5_
Assert that ```[//form/div[6]]``` inner text is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --text --gt:1}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Rhino Literal_
```
assert {{$ --text --gt:0}} on {//form/div[6]}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --text --gt:1}}",
    ElementToActOn = "//form/div[6]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --text --gt:1}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --text --gt:1}}",
    elementToActOn: "//form/div[6]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --text --gt:1}}")
        .setElementToActOn("//form/div[6]");
```

***

### _Example no. 6_
Assert that ```[//form/div[6]]``` inner text is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --text --lt:1}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Rhino Literal_
```
assert {{$ --text --lt:1}} on {//form/div[6]}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --text --lt:1}}",
    ElementToActOn = "//form/div[6]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --text --lt:1}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --text --lt:1}}",
    elementToActOn: "//form/div[6]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --text --lt:1}}")
        .setElementToActOn("//form/div[6]");
```

***

### _Example no. 7_
Assert that ```[//form/div[6]]``` inner text is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --text --ge:1}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Rhino Literal_
```
assert {{$ --text --ge:1}} on {//form/div[6]}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --text --ge:1}}",
    ElementToActOn = "//form/div[6]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --text --ge:1}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --text --ge:1}}",
    elementToActOn: "//form/div[6]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --text --ge:1}}")
        .setElementToActOn("//form/div[6]");
```

***

### _Example no. 8_
Assert that ```[//form/div[6]]``` inner text is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --text --le:1}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Rhino Literal_
```
assert {{$ --text --le:1}} on {//form/div[6]}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --text --le:1}}",
    ElementToActOn = "//form/div[6]"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --text --le:1}}",
    "elementToActOn": "//form/div[6]"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --text --le:1}}",
    elementToActOn: "//form/div[6]"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --text --le:1}}")
        .setElementToActOn("//form/div[6]");
```

## Examples: _title_
### _Example no. 1_
Assert that ```[IWebDriver.Title]``` _**equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --title --eq:active}}"
}
```

#### _Rhino Literal_
```
assert {{$ --title --eq:active}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --title --eq:active}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --title --eq:active}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --title --eq:active}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --title --eq:active}}");
```

***

### _Example no. 2_
Assert that ```[IWebDriver.Title]``` _**not equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --title --ne:active}}"
}
```

#### _Rhino Literal_
```
assert {{$ --title --ne:active}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --title --ne:active}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --title --ne:active}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --title --ne:active}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --title --ne:active}}");
```

***

### _Example no. 3_
Assert that ```[IWebDriver.Title]``` _**matches**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --title --match:^active$}}"
}
```

#### _Rhino Literal_
```
assert {{$ --title --match:^active$}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --title --match:^active$}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --title --match:^active$}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --title --match:^active$}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --title --match:^active$}}");
```

***

### _Example no. 4_
Assert that ```[IWebDriver.Title]``` _**not match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --title --not_match:^active$}}"
}
```

#### _Rhino Literal_
```
assert {{$ --title --not_match:^active$}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --title --not_match:^active$}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --title --not_match:^active$}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --title --not_match:^active$}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --title --not_match:^active$}}");
```

***

### _Example no. 5_
Assert that ```[IWebDriver.Title]``` is _***greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --title --gt:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --title --gt:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --title --gt:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --title --gt:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --title --gt:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --title --gt:1}}");
```

***

### _Example no. 6_
Assert that ```[IWebDriver.Title]``` is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --title --lt:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --title --lt:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --title --lt:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --title --lt:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --title --lt:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --title --lt:1}}");
```

***

### _Example no. 7_
Assert that ```[IWebDriver.Title]``` is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --title --ge:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --title --ge:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --title --ge:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --title --ge:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --title --ge:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --title --ge:1}}");
```

***

### _Example no. 8_
Assert that ```[IWebDriver.Title]``` is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --title --le:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --title --le:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --title --le:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --title --le:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --title --le:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --title --le:1}}");
```

## Examples: _url_
### _Example no. 1_
Assert that ```[IWebDriver.Url]``` _**equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --url --eq:active}}"
}
```

#### _Rhino Literal_
```
assert {{$ --url --eq:active}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --url --eq:active}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --url --eq:active}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --url --eq:active}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --url --eq:active}}");
```

***

### _Example no. 2_
Assert that ```[IWebDriver.Url]``` _**not equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --url --ne:active}}"
}
```

#### _Rhino Literal_
```
assert {{$ --url --ne:active}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --url --ne:active}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --url --ne:active}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --url --ne:active}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --url --ne:active}}");
```

***

### _Example no. 3_
Assert that ```[IWebDriver.Url]``` _**matches**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --url --match:^active$}}"
}
```

#### _Rhino Literal_
```
assert {{$ --url --match:^active$}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --url --match:^active$}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --url --match:^active$}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --url --match:^active$}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --url --match:^active$}}");
```

***

### _Example no. 4_
Assert that ```[IWebDriver.Url]``` _**not match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --url --not_match:^active$}}"
}
```

#### _Rhino Literal_
```
assert {{$ --url --not_match:^active$}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --url --not_match:^active$}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --url --not_match:^active$}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --url --not_match:^active$}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --url --not_match:^active$}}");
```

***

### _Example no. 5_
Assert that ```[IWebDriver.Url]``` is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --url --gt:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --url --gt:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --url --gt:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --url --gt:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --url --gt:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --url --gt:1}}");
```

***

### _Example no. 6_
Assert that ```[IWebDriver.Url]``` is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --url --lt:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --url --lt:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --url --lt:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --url --lt:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --url --lt:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --url --lt:1}}");
```

***

### _Example no. 7_
Assert that ```[IWebDriver.Url]``` is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --url --ge:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --url --ge:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --url --ge:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --url --ge:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --url --ge:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --url --ge:1}}");
```

***

### _Example no. 8_
Assert that ```[IWebDriver.Title]``` is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --url --le:1}}"
}
```

#### _Rhino Literal_
```
assert {{$ --url --le:1}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --url --le:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --url --le:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --url --le:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --url --le:1}}");
```

## Examples: _visible_
### _Example no. 1_
Assert that ```<input>``` element is ```[visible]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --visible}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Rhino Literal_
```
assert {{$ --visible}} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --visible}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --visible}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --visible}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --visible}}")
        .setElementToActOn("//form/div[6]/input");
```

## Examples: _windows_count_
### _Example no. 1_
Assert that ```[IWebDriver.WindowHandles]``` count _**equals**_ ```[0]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --windows_count --eq:0}}"
}
```

#### _Rhino Literal_
```
assert {{$ --windows_coutn --eq:0}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --windows_count --eq:0}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --windows_count --eq:0}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --windows_count --eq:0}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --windows_count --eq:0}}");
```

***

### _Example no. 2_
Assert that ```[IWebDriver.WindowHandles]``` count _**not equals**_ ```[0]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --windows_count --ne:0}}"
}
```

#### _Rhino Literal_
```
assert {{$ --windows_coutn --ne:0}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --windows_count --ne:0}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --windows_count --ne:0}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --windows_count --ne:0}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --windows_count --ne:0}}");
```

***

### _Example no. 3_
Assert that ```[IWebDriver.WindowHandles]``` count _**matches**_ [1\\d+].

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --windows_count --match:1\\d+}}"
}
```

#### _Rhino Literal_
```
assert {{$ --windows_count --match:1\d+}}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --windows_count --match:1\\d+}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --windows_count --match:1\\d+}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --windows_count --match:1\\d+}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --windows_count --match:1\\d+}}");
```

***

### _Example no. 4_
Assert that ```[IWebDriver.WindowHandles]``` count _**not match**_ ```[1\\d+]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --windows_count --not_match:1\\d+}}"
}
```

#### _Rhino Literal_
assert {{$ --windows_count --not_match:1\d+}}

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --windows_count --not_match:1\\d+}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --windows_count --not_match:1\\d+}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --windows_count --not_match:1\\d+}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --windows_count --not_match:1\\d+}}");
```

***

### _Example no. 5_
Assert that ```[IWebDriver.WindowHandles]``` count is _**greater than**_ [1].

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --windows_count --gt:1}}"
}
```

#### _Rhino Literal_
assert {{$ --windows_count --gt:1}}

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --windows_count --gt:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --windows_count --gt:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --windows_count --gt:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --windows_count --gt:1}}");
```

***

### _Example no. 6_
Assert that ```[IWebDriver.WindowHandles]``` count is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --windows_count --lt:1}}"
}
```

#### _Rhino Literal_
assert {{$ --windows_count --lt:1}}

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --windows_count --lt:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --windows_count --lt:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --windows_count --lt:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --windows_count --lt:1}}");
```

***

### _Example no. 7_
Assert that ```[IWebDriver.WindowHandles]``` count is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --windows_count --ge:1}}"
}
```

#### _Rhino Literal_
assert {{$ --windows_count --ge:1}}

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --windows_count --ge:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --windows_count --ge:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --windows_count --ge:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --windows_count --ge:1}}");
```

***

### _Example no. 8_
Assert that ```[IWebDriver.WindowHandles]``` count is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Assert",
    "argument": "{{$ --windows_count --le:1}}"
}
```

#### _Rhino Literal_
assert {{$ --windows_count --le:1}}

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Assert,
    Argument = "argument": "{{$ --windows_count --le:1}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Assert",
    "argument": "{{$ --windows_count --le:1}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Assert",
    argument: "{{$ --windows_count --le:1}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Assert")
        .setArgument("{{$ --windows_count --le:1}}");
```