## Description
Load a new web page in the current browser window. This is done using an ```HTTP GET``` operation and the method will block until the load is complete. This action supports locators, elements, attributes, macros and regular expressions.

## Scope
**Web**, **Mobile Web**

## Properties
| Property                      | Description                                           |
|-------------------------------|-------------------------------------------------------|
| _**argument**_                | Plugin conditions and additional information.         |
| _**elementAttributeToActOn**_ | The element attribute from which to extract information for action execution. If not specified, information will be taken from the element inner text.|
| _**elementToActOn**_          | The locator value by which the element will be found. |
| _**locator**_                 | The locator type by which the element will be found.  |
| _**regularExpression**_       |A pattern by which the extracted information will be evaluated. Returns the first match.|

## Command Line Arguments (CLI)
### _blank_
Opens the URL address using ```_blank``` property (under new tab or window).

### _url_
The ```URL``` address to navigate to. If the action ```argument``` is the ```URL``` to navigate to, this argument is not mandatory (see examples).

## W3C Web Driver Protocol
[https://www.w3.org/TR/webdriver/#navigate-to](https://www.w3.org/TR/webdriver/#navigate-to)

## Examples
### _Example no. 1_
Navigate to ```http://m.noaddress.io```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "GoToUrl",
    "argument": "http://m.noaddress.io"
}
```

#### _Rhino Literal_
```
go to url {http://m.noaddress.io}

// aliases (alternatives)
open {http://m.noaddress.io}
navigate to {http://m.noaddress.io}
go to {http://m.noaddress.io}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.GoToUrl,
    Argument = "http://m.noaddress.io"
};

// option no.2
var actionRule = new
{
    ActionType = "GoToUrl",
    Argument = "http://m.noaddress.io"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "GoToUrl",
    "argument": "http://m.noaddress.io"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "GoToUrl",
    argument: "http://m.noaddress.io"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("GoToUrl")
        .setArgument("http://m.noaddress.io");
```

***

### _Example no. 2_
Navigate to ```http://m.noaddress.io``` using ```_blank``` operation (new tab or window).

#### _Action Rule (JSON)_
```js
{
    "actionType": "GoToUrl",
    "argument": "{{$ --url:http://m.noaddress.io --blank}}"
}
```

#### _Rhino Literal_
```
go to url {{$ --url:http://m.noaddress.io --blank}}

// aliases (alternatives)
open {{$ --url:http://m.noaddress.io --blank}}
navigate to {{$ --url:http://m.noaddress.io --blank}}
go to {{$ --url:http://m.noaddress.io --blank}}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.GoToUrl,
    Argument = "{{$ --url:http://m.noaddress.io --blank}}"
};

// option no.2
var actionRule = new
{
    ActionType = "GoToUrl",
    Argument = "{{$ --url:http://m.noaddress.io --blank}}"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "GoToUrl",
    "argument": "{{$ --url:http://m.noaddress.io --blank}}"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "GoToUrl",
    argument: "{{$ --url:http://m.noaddress.io --blank}}"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("GoToUrl")
        .setArgument("{{$ --url:http://m.noaddress.io --blank}}");
```

***

### _Example no. 3_
Gets the ```text``` content of the element found by the given locator and pass it as ```URL``` to the current browser.

#### _Action Rule (JSON)_
```js
{
    "actionType": "GoToUrl",
    "elementToActOn": "//div/a"
}
```

#### _Rhino Literal_
```
go to url on {//div/a}

// aliases (alternatives)
open on {//div/a}
navigate to on {//div/a}
go to on {//div/a}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.GoToUrl,
    ElementToActOn = "//div/a"
};

// option no.2
var actionRule = new
{
    ActionType = "GoToUrl",
    ElementToActOn = "//div/a"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "GoToUrl",
    "elementToActOn": "//div/a"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "GoToUrl",
    elementToActOn: "//div/a"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("GoToUrl")
        .setElementToActOn("//div/a");
```

***

### _Example no. 4_
Gets the ```text``` content of the element found by the given locator and pass it as ```URL``` to a new browser tab or window.

#### _Action Rule (JSON)_
```js
{
    "actionType": "GoToUrl",
    "argument": "{{$ --blank}}",
    "elementToActOn": "//div/a"
}
```

#### _Rhino Literal_
```
go to url {{$ --blank}} on {//div/a}

// aliases (alternatives)
open {{$ --blank}} on {//div/a}
navigate to {{$ --blank}} on {//div/a}
go to {{$ --blank}} on {//div/a}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.GoToUrl,
    Argument = "{{$ --blank}}",
    ElementToActOn = "//div/a"
};

// option no.2
var actionRule = new
{
    ActionType = "GoToUrl",
    Argument = "{{$ --blank}}",
    ElementToActOn = "//div/a"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "GoToUrl",
    "argument": "{{$ --blank}}",
    "elementToActOn": "//div/a"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "GoToUrl",
    argument: "{{$ --blank}}",
    elementToActOn: "//div/a"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("GoToUrl")
        .setArgument("{{$ --blank}}")
        .setElementToActOn("//div/a");
```

***

### _Example no. 5_
Gets the ```href``` attribute value of the element found by the given locator and pass it as ```URL``` to the current browser.

#### _Action Rule (JSON)_
```js
{
    "actionType": "GoToUrl",
    "elementToActOn": "//div/a",
    "elementAttributeToActOn": "href"
}
```

#### _Rhino Literal_
```
go to url on {//div/a} from {href}

// aliases (alternatives)
open on {//div/a} from {href}
navigate to on {//div/a} from {href}
go to on {//div/a} from {href}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.GoToUrl,
    ElementToActOn = "//div/a",
    ElementAttributeToActOn = "href"
};

// option no.2
var actionRule = new
{
    ActionType = "GoToUrl",
    ElementToActOn = "//div/a",
    ElementAttributeToActOn = "href"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "GoToUrl",
    "elementToActOn": "//div/a",
    "elementAttributeToActOn" : "href"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "GoToUrl",
    elementToActOn: "//div/a",
    elementAttributeToActOn: "href"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("GoToUrl")
        .setElementToActOn("//div/a")
        .setElementAttributeToActOn("href");
```

***

### _Example no. 6_
Gets the first match from the element ```href``` attribute value, found by the given locator, filtered by the given pattern and pass it as ```URL``` to the current browser.

#### _Action Rule (JSON)_
```js
{
    "actionType": "GoToUrl",
    "elementToActOn": "//div/a",
    "elementAttributeToActOn": "href",
    "regularExpression": "http://m.noaddress.io"
}
```

#### _Rhino Literal_
```
go to url on {//div/a} from {href} filter {http://m.noaddress.io}

// aliases (alternatives)
open on {//div/a} from {href} filter {http://m.noaddress.io}
navigate to on {//div/a} from {href} filter {http://m.noaddress.io}
go to on {//div/a} from {href} filter {http://m.noaddress.io}
```

#### _CSharp_
```csharp
// option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.GoToUrl,
    ElementToActOn = "//div/a",
    ElementAttributeToActOn = "href",
    RegularExpression = "http://m.noaddress.io"
};

// option no.2
var actionRule = new
{
    ActionType = "GoToUrl",
    ElementToActOn = "//div/a",
    ElementAttributeToActOn = "href",
    RegularExpression = "http://m.noaddress.io"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "GoToUrl",
    "elementToActOn": "//div/a",
    "elementAttributeToActOn" : "href",
    "regularExpression": "http://m.noaddress.io"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "GoToUrl",
    elementToActOn: "//div/a",
    elementAttributeToActOn: "href",
    regularExpression: "http://m.noaddress.io"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("GoToUrl")
        .setElementToActOn("//div/a")
        .setElementAttributeToActOn("href")
        .setRegularExpression("http://m.noaddress.io");
```