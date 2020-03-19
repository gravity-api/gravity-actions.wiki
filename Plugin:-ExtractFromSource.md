## Description
Executes the extraction rules collection provided under this WebAutomation and return or populates the data collected. Due to the nature of this action, it _**supports only XPath locator**_. This action will executes the extraction on the _**page source**_.

> You must mark the extraction rule with ```PageSource = true;``` in order for this plugin to collect your extractions.

> The page source is the ```HTML``` code received when sending ```GET``` request with the requested page URL. It is the raw HTML as retrieved from the server, before any injections or Java Script.

## Scope
**Web**, **Mobile Web**.

## Properties
| Property             | Description                                           |
|----------------------|-------------------------------------------------------|
| _**argument**_       | Plugin conditions and additional information.         |

## Command Line Arguments (CLI)
### _extractions_
Comma separated, zero-based index of the extractions to execute, under your extraction rules collection. Leaving this value empty, will execute all ```PageSource``` based extractions. Each extraction will be returned under a separate extraction results.
| Value          | Description                                                                             |
|----------------|-----------------------------------------------------------------------------------------|
| _**0,1,4**_    | Executes extraction rules 0, 1 and 4 if their ```PageSource``` attribute is ```true```  |

## W3C Web Driver Protocol
_None_

## Examples
### _Example no. 1_
Extracts the inner text of all root elements, found in the page source.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        { 
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        { 
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        { 
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

### _Example no. 2_
Extracts the inner text of all root elements, found in the page source and apply a pattern on it.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "regularExpression": "foo bar",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            RegularExpression = "foo bar", 
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            RegularExpression = "foo bar", 
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "regularExpression": "foo bar", 
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "regularExpression": "foo bar", 
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .setRegularExpression(expression: "foo bar");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 3_
Extracts a value from a given attribute for all root elements, found in the page source.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementAttributeToActOn": "class",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementAttributeToActOn = "class", 
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementAttributeToActOn = "class", 
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementAttributeToActOn": "class", 
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementAttributeToActOn": "class", 
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .setElementAttributeToActOn(onAttribute: "class")
    .setRegularExpression(expression: "foo bar");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 4_
Extracts a value from a given attribute for all root elements, found in the page source and apply a pattern on it.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementAttributeToActOn": "class",
            "regularExpression": "foo bar",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            RegularExpression = "foo bar",
            ElementAttributeToActOn = "class", 
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            RegularExpression = "foo bar",
            ElementAttributeToActOn = "class", 
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "regularExpression": "foo bar",
            "elementAttributeToActOn": "class", 
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "regularExpression": "foo bar",
            "elementAttributeToActOn": "class", 
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .setElementAttributeToActOn(onAttribute: "class")
    .setRegularExpression(expression: "foo bar");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 5_
Extracts the inner text of the given element under all root elements, found in the page source.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementToActOn = "./span[1]",
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementToActOn = "./span[1]",
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .elementToActOn(onElement: "./span[1]");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 5_
Extracts the inner text of the given element under all root elements, found in the page source.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementToActOn = "./span[1]",
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementToActOn = "./span[1]",
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .elementToActOn(onElement: "./span[1]");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 6_
Extracts the inner text of the given element under all root elements, found in the page source and apply a pattern on it.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "regularExpression": "foo bar",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementToActOn = "./span[1]",
            RegularExpression = "foo bar",
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementToActOn = "./span[1]",
            RegularExpression = "foo bar",
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "regularExpression": "foo bar",
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "regularExpression": "foo bar",
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .elementToActOn(onElement: "./span[1]")
    .setRegularExpression(expression: "foo bar");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 7_
Extracts the attribute value of the given element under all root elements, found in the page source.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "elementAttributeToActOn": "class",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementToActOn = "./span[1]",
            ElementAttributeToActOn = "class",
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementToActOn = "./span[1]",
            ElementAttributeToActOn = "class",
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "elementAttributeToActOn": "class",
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "elementAttributeToActOn": "class",
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .elementToActOn(onElement: "./span[1]")
    .setElementAttributeToActOn(onAttribute: "class");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 8_
Extracts the attribute value of the given element under all root elements, found in the page source and apply a pattern on it.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "elementAttributeToActOn": "class",
            "regularExpression": "foo bar",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementToActOn = "./span[1]",
            ElementAttributeToActOn = "class",
            RegularExpression = "foo bar",
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementToActOn = "./span[1]",
            ElementAttributeToActOn = "class",
            RegularExpression = "foo bar",
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "elementAttributeToActOn": "class",
            "regularExpression": "foo bar",
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "elementAttributeToActOn": "class",
            "regularExpression": "foo bar",
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .elementToActOn(onElement: "./span[1]")
    .setElementAttributeToActOn(onAttribute: "class")
    .setRegularExpression(expression: "foo bar");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 9_
Extracts the outer HTML of all root elements.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementAttributeToActOn": "html",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementAttributeToActOn = "html",
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementAttributeToActOn = "html",
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementAttributeToActOn": "html",
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementAttributeToActOn": "html",
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .setElementAttributeToActOn(onAttribute: "html");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 10_
Extracts the outer HTML of the given element under all root elements.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "elementAttributeToActOn": "html",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementToActOn = "./span[1]",
            ElementAttributeToActOn = "html",
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementToActOn = "./span[1]",
            ElementAttributeToActOn = "html",
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "elementAttributeToActOn": "html",
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "./span[1]",
            "elementAttributeToActOn": "html",
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .setElementToActOn("./span[1]")
    .setElementAttributeToActOn(onAttribute: "html");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 11_
Extracts inner text of the given absolute element for all root elements (will be the same for all extractions on the same page).

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "//p[1]",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementToActOn = "//p[1]",
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementToActOn = "//p[1]",
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "//p[1]",
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "//p[1]",
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .setElementToActOn("//p[1]");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```

***

### _Example no. 11_
Extracts the attribute value of the given absolute element for all root elements (will be the same for all extractions on the same page).

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "//p[1]",
            "elementAttributeToActOn": "id",
            "key": "data"
        }
    ]
}
```

#### _Rhino Literal_
Not supported by literal engine.

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    ActionType = WebPlugins.ExtractFromSource
};

// action rule - option no.2
var actionRule = new
{
    ActionType = "ExtractFromSource"
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new ContentEntry[]
    {
        new ContentEntry
        {
            ElementToActOn = "//p[1]",
            ElementAttributeToActOn = "id",
            Key = "data"
        }
    }
};

// extraction rule - option no.2
var extractionRule = new
{
    PageSource = true,
    RootElementToExtractFrom = "//div",
    ElementsToExtract = new[]
    {
        new
        {
            ElementToActOn = "//p[1]",
            ElementAttributeToActOn = "id",
            Key = "data"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "pageSource": True,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "//p[1]",
            "elementAttributeToActOn": "id",
            "key": "data" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "actionType": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    "pageSource": true,
    "rootElementToExtractFrom": "//div",
    "elementsToExtract": [
        {
            "elementToActOn": "//p[1]",
            "elementAttributeToActOn": "id",
            "key": "data"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setActionType(actionType: "ExtractFromSource");

// extration rule
ContentEntry contentEntry = new ContentEntry(key: "data")
    .setElementToActOn("//p[1]")
    .setElementAttributeToActOn("id");

ExtractionRule extractionRule = new ExtractionRule()
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(contentEntry);
```