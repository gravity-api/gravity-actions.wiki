## Content
* [Examples: _**attribute**_](#examples-attribute)
* [Examples: _**count**_](#examples-count)
* [Examples: _**disabled**_](#examples-disabled)

## Examples: _attribute_
### _Example no. 1_
Assert that ```[class]``` attribute of an element _**equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --eq:active}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --eq:active}} from {class} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --eq:active}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "class"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --eq:active}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --eq:active}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "class"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --eq:active}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("class");
```

***

### _Example no. 2_
Assert that ```[class]``` attribute of an element _**not equals**_ ```[active]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --ne:active}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --ne:active}} from {class} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --ne:active}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "class"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --ne:active}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --ne:active}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "class"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --ne:active}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("class");
```

***

### _Example no. 3_
Assert that ```[class]``` attribute of an element _**match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --match:^active$}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --match:^active$}} from {class} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --match:^active$}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "class"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --match:^active$}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --match:^active$}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "class"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --match:^active$}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("class");
```

***

### _Example no. 4_
Assert that ```[class]``` attribute of an element _**not match**_ ```[^active$]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --not_match:^active$}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --not_match:^active$}} from {class} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --not_match:^active$}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "class"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --not_match:^active$}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "class"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --not_match:^active$}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "class"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --not_match:^active$}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("class");
```

***

### _Example no. 5_
Assert that ```[id]``` attribute of an element is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --gt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --gt:1}} from {id} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --gt:1}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "id"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --gt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --gt:1}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --gt:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("id");
```

***

### _Example no. 6_
Assert that ```[id]``` attribute of an element is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --lt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --lt:1}} from {id} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --lt:1}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "id"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --lt:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --lt:1}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --lt:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("id");
```

***

### _Example no. 7_
Assert that ```[id]``` attribute of an element is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --ge:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --ge:1}} from {id} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --ge:1}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "id"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --ge:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --ge:1}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --ge:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("id");
```

***

### _Example no. 8_
Assert that ```[id]``` attribute of an element is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
    "argument": "{{$ --attribute --le:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id"
}
```

#### _Rhino Literal_
```
assert {{$ --attribute --le:1}} from {id} on {//form/div[6]/input}
```

#### _CSharp_
```csharp
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --attribute --le:1}}",
    ElementToActOn = "//form/div[6]/input",
    ElementAttributeToActOn = "id"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --attribute --le:1}}",
    "elementToActOn": "//form/div[6]/input",
    "elementAttributeToActOn": "id"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --attribute --le:1}}",
    elementToActOn: "//form/div[6]/input",
    elementAttributeToActOn: "id"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --attribute --le:1}}")
        .setElementToActOn("//form/div[6]/input")
        .setElementAttributeToActOn("id");
```

## Examples: _count_
### _Example no. 1_
Assert that ```[//form/div[6]/input]``` elements count _**equals**_ ``[0]``.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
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
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --eq:0}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --eq:0}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --eq:0}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --eq:0}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 2_
Assert that ```[//form/div[6]/input]``` elements count _**not equals**_ ```[0]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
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
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --ne:0}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --ne:0}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --ne:0}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --ne:0}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 3_
Assert that ```[//form/div[6]/input]``` elements count _**match**_ ```[1\\d+]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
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
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --match:1\\d+}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --match:1\\d+}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --match:1\\d+}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --match:1\\d+}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 4_
Assert that ```[//form/div[6]/input]``` elements count _**not match**_ ```[1\\d+]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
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
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --not_match:1\\d+}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --not_match:1\\d+}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --not_match:1\\d+}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --not_match:1\\d+}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 5_
Assert that ```[//form/div[6]/input]``` elements count is _**greater than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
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
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --gt:1}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --gt:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --gt:1}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --gt:1}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 6_
Assert that ```[//form/div[6]/input]``` elements count is _**lower than**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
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
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --lt:1}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --lt:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --lt:1}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --lt:1}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 7_
Assert that ```[//form/div[6]/input]``` elements count is _**greater or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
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
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --ge:1}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --ge:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --ge:1}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --ge:1}}")
        .setElementToActOn("//form/div[6]/input");
```

***

### _Example no. 8_
Assert that ```[//form/div[6]/input]``` elements count is _**lower or equal**_ ```[1]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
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
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --count --le:1}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --count --le:1}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --count --le:1}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --count --le:1}}")
        .setElementToActOn("//form/div[6]/input");
```

## Examples: _disabled_
### _Example no. 1_
Assert that ```<input>``` element is ```[disabled]```.

#### _Action Rule (JSON)_
```js
{
    "actionType": "Condition",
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
    ActionType = CommonPlugins.Condition,
    Argument = "argument": "{{$ --disabled}}",
    ElementToActOn = "//form/div[6]/input"
};
```

#### _Python_
```python
action_rule = {
    "actionType": "Condition",
    "argument": "{{$ --disabled}}",
    "elementToActOn": "//form/div[6]/input"
}
```

#### _Java Script_
```js
var actionRule = {
    actionType: "Condition",
    argument: "{{$ --disabled}}",
    elementToActOn: "//form/div[6]/input"
};
```

#### _Java_
```java
ActionRule actionRule = new ActionRule()
        .setActionType("Condition")
        .setArgument("{{$ --disabled}}")
        .setElementToActOn("//form/div[6]/input");
```