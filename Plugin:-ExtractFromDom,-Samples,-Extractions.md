## Examples
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column.

#### _Action Rule (JSON)_
```js
// action rule
{
    "actionType": "ExtractFromDom"
}

// extraction rule
{
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "elementsToExtract": [
        {
            "key": "FirstName"
        }
    ]
}
```

#### _Rhino Literal_
```
extract from dom on {//td[contains(@id,'student_first_name')]}
    < column {FirstName}
```

#### _CSharp_
```csharp
// action rule
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.ExtractFromDom
};

// extraction rule
var contentEntries = new[]
{
    new ContentEntry { Key = "FirstName" }
};
var extraction = new ExtractionRule
{
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    ElementsToExtract = contentEntries
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromDom"
}

# extraction rule
content_entries = [
    {
        "key": "FirstName"
    }
]
extraction = {
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "elementsToExtract": content_entries
}
```

#### _Java Script_
```js
// action rule
var actionRule = {
    actionType: "ExtractFromDom"
}

// extraction rule
var contentEntries = [
    {
        key: "FirstName"
    }
]
var extraction = {
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    elementsToExtract: content_entries
}
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule().setActionType("ExtractFromDom");

// extraction rule
ContentEntry[] contentEntries = new EntriesBuilder()
        .addEntries(new ContentEntry().setKey("FirstName"))
        .build();

ExtractionRule extraction = new ExtractionRule()
        .setRootElementToExtractFrom("//td[contains(@id,'student_first_name')]")
        .setElementsToExtract(contentEntries);
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract only the first character from all students ```First Name``` into a table with ```FirstName``` column.

#### _Action Rule (JSON)_
```js
// action rule
{
    "actionType": "ExtractFromDom"
}

// extraction rule
{
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "elementsToExtract": [
        {
            "key": "FirstName",
            "regularExpression": "^\\w{1}"
        }
    ]
}
```

#### _Rhino Literal_
```
extract from dom on {//td[contains(@id,'student_first_name')]}
    < column {FirstName} filter {^\w{1}}
```

#### _CSharp_
```csharp
// action rule
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.ExtractFromDom
};

// extraction rule
var contentEntries = new[]
{
    new ContentEntry { Key = "FirstName", RegularExpression: "^\\w{1}" }
};
var extraction = new ExtractionRule
{
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    ElementsToExtract = contentEntries
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromDom"
}

# extraction rule
content_entries = [
    {
        "key": "FirstName",
        "regularExpression": "^\\w{1}"
    }
]
extraction = {
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "elementsToExtract": content_entries
}
```

#### _Java Script_
```js
// action rule
var actionRule = {
    actionType: "ExtractFromDom"
}

// extraction rule
var contentEntries = [
    {
        key: "FirstName",
        regularExpression: "^\\w{1}"
    }
]
var extraction = {
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    elementsToExtract: content_entries
}
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule().setActionType("ExtractFromDom");

// extraction rule
ContentEntry[] contentEntries = new EntriesBuilder()
        .addEntries(
            new ContentEntry()
                    .setKey("FirstName")
                    .setRegularExpression("^\\w{1}"))
        .build();

ExtractionRule extraction = new ExtractionRule()
        .setRootElementToExtractFrom("//td[contains(@id,'student_first_name')]")
        .setElementsToExtract(contentEntries);
```

***

### _Example no. 3_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract the HTML ``id`` property, from all students ```First Name``` HTML element, into a table with ```FirstName``` column.

#### _Action Rule (JSON)_
```js
// action rule
{
    "actionType": "ExtractFromDom"
}

// extraction rule
{
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "elementsToExtract": [
        {
            "key": "FirstName",
            "elementAttributeToActOn": "id"
        }
    ]
}
```

#### _Rhino Literal_
```
extract from dom on {//td[contains(@id,'student_first_name')]}
    < column {FirstName} from {id}
```

#### _CSharp_
```csharp
// action rule
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.ExtractFromDom
};

// extraction rule
var contentEntries = new[]
{
    new ContentEntry { Key = "FirstName", ElementAttributeToActOn: "id" }
}
var extraction = new ExtractionRule
{
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    ElementsToExtract = contentEntries
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromDom"
}

# extraction rule
content_entries = [
    {
        "key": "FirstName",
        "elementAttributeToActOn": "id"
    }
]
extraction = {
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "elementsToExtract": content_entries
}
```

#### _Java Script_
```js
// action rule
var actionRule = {
    actionType: "ExtractFromDom"
}

// extraction rule
var contentEntries = [
    {
        key: "FirstName",
        elementAttributeToActOn: "id"
    }
]
var extraction = {
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    elementsToExtract: content_entries
}
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule().setActionType("ExtractFromDom");

// extraction rule
ContentEntry[] contentEntries = new EntriesBuilder()
        .addEntries(
            new ContentEntry()
                    .setKey("FirstName")
                    .setElementAttributeToActOn("id"))
        .build();

ExtractionRule extraction = new ExtractionRule()
        .setRootElementToExtractFrom("//td[contains(@id,'student_first_name')]")
        .setElementsToExtract(contentEntries);
```

***

### _Example no. 4_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` and ```Last Name``` into a table with ```FirstName``` and ```Last Name``` columns.

> :information_source: This approach caching the root element and performes a search in it, using relative ```XPath```. If you will use an absolute ```XPath```, the search will be performed on the page level and not within the cached element.

#### _Action Rule (JSON)_
```js
// action rule
{
    "actionType": "ExtractFromDom"
}

// extraction rule
{
    "rootElementToExtractFrom": "//tbody/tr",
    "elementsToExtract": [
        {
            "key": "FirstName",
            "elementToActOn": ".//td[contains(@id,'student_first_name')]"
        },
        {
            "key": "LastName",
            "elementToActOn": ".//td[contains(@id,'student_last_name')]"
        }        
    ]
}
```

#### _Rhino Literal_
```
extract from dom on {//td[contains(@id,'student_first_name')]}
    < column {FirstName} take {.//td[contains(@id,'student_first_name')]}
    < column {LastName} take {.//td[contains(@id,'student_last_name')]}
```

#### _CSharp_
```csharp
// action rule
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.ExtractFromDom
};

// extraction rule
var contentEntries = new[]
{
    new ContentEntry
    { 
        Key = "FirstName",
        ElementToActOn: ".//td[contains(@id,'student_first_name')]"
    },
    new ContentEntry
    { 
        Key = "LastName",
        ElementToActOn: ".//td[contains(@id,'student_last_name')]"
    }    
};
var extraction = new ExtractionRule
{
    RootElementToExtractFrom = "//tbody/tr",
    ElementsToExtract = contentEntries
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromDom"
}

# extraction rule
content_entries = [
    {
        "key": "FirstName",
        "elementToActOn": ".//td[contains(@id,'student_first_name')]"
    },
    {
        "key": "LastName",
        "elementToActOn": ".//td[contains(@id,'student_last_name')]"
    } 
]
extraction = {
    "rootElementToExtractFrom": "//tbody/tr",
    "elementsToExtract": content_entries
}
```

#### _Java Script_
```js
// action rule
var actionRule = {
    actionType: "ExtractFromDom"
}

// extraction rule
var contentEntries = [
    {
        key: "FirstName",
        elementToActOn: ".//td[contains(@id,'student_first_name')]"
    },
    {
        key: "LastName",
        elementToActOn: ".//td[contains(@id,'student_last_name')]"
    } 
]
var extraction = {
    rootElementToExtractFrom: "//tbody/tr",
    elementsToExtract: content_entries
}
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule().setActionType("ExtractFromDom");

// extraction rule
ContentEntry[] contentEntries = new EntriesBuilder()
        .addEntries(
            new ContentEntry()
                    .setKey("FirstName")
                    .setElementToActOn(".//td[contains(@id,'student_first_name')]"),
            new ContentEntry()
                    .setKey("LastName")
                    .setElementToActOn(".//td[contains(@id,'student_last_name')]"))
        .build();

ExtractionRule extraction = new ExtractionRule()
        .setRootElementToExtractFrom("//tbody/tr")
        .setElementsToExtract(contentEntries);
```

### _Example no. 5_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract the ```HTML Markup``` of all students ```First Name``` HTML element, into a table with ```FirstName``` column.

#### _Action Rule (JSON)_
```js
// action rule
{
    "actionType": "ExtractFromDom"
}

// extraction rule
{
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "elementsToExtract": [
        {
            "key": "FirstName",
            "elementAttributeToActOn": "html"
        }
    ]
}
```

#### _Rhino Literal_
```
extract from dom on {//td[contains(@id,'student_first_name')]}
    < column {FirstName} from {html}
```

#### _CSharp_
```csharp
// action rule
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.ExtractFromDom
};

// extraction rule
var contentEntries = new[]
{
    new ContentEntry { Key = "FirstName", ElementAttributeToActOn: "html" }
};
var extraction = new ExtractionRule
{
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    ElementsToExtract = contentEntries
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromDom"
}

# extraction rule
content_entries = [
    {
        "key": "FirstName",
        "elementAttributeToActOn": "html"
    }
]
extraction = {
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "elementsToExtract": content_entries
}
```

#### _Java Script_
```js
// action rule
var actionRule = {
    actionType: "ExtractFromDom"
}

// extraction rule
var contentEntries = [
    {
        key: "FirstName",
        elementAttributeToActOn: "html"
    }
]
var extraction = {
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    elementsToExtract: content_entries
}
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule().setActionType("ExtractFromDom");

// extraction rule
ContentEntry[] contentEntries = new EntriesBuilder()
        .addEntries(
            new ContentEntry()
                    .setKey("FirstName")
                    .setElementAttributeToActOn("html"))
        .build();

ExtractionRule extraction = new ExtractionRule()
        .setRootElementToExtractFrom("//td[contains(@id,'student_first_name')]")
        .setElementsToExtract(contentEntries);
```

***

### _Example no. 6_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` and ```First Course``` from ```Details``` page, into a table with ```FirstName``` column.

> This sample includes sub actions under ```ContentEntry``` and de-stale the elements once navigating back.

#### _Action Rule (JSON)_
```js
// action rule
{
    "actionType": "ExtractFromDom"
}

// extraction rule
{
    "rootElementToExtractFrom": "//tbody/tr",
    "elementsToExtract": [
        {
            "key": "FirstName",
            "elementToActOn": ".//td[contains(@id,'student_first_name')]",
            "actions": [
                {
                    "actionType": "Click",
                    "elementToActOn": "Details",
                    "locator": "LinkText"
                }
            ]
        },
        {
            "key": "Course",
            "elementToActOn": "//tbody/tr/td[1]",
            "actions": [
                {
                    "actionType": "NavigateBack"
                }
            ]            
        }
    ]
}
```

#### _Rhino Literal_
```
extract from dom on {//tbody/tr}
    < column {FirstName} take {ht.//td[contains(@id,'student_first_name')]ml}
          > click on {Details} using {link text}
    < column {Course} take {"//tbody/tr/td[1]"}
          > navigate back
```

#### _CSharp_
```csharp
// action rule
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.ExtractFromDom
};

// extraction rule
var firstNameEntryActions = new[]
{
    new ActionRule
    {
        ActionType = CommonPlugins.Click,
        ElementToActOn = "Details",
        Locator = LocatorType.LinkText
    }
};
var firstNameEntry = new ContentEntry
{
    Key = "FirstName",
    ElementToActOn = ".//td[contains(@id,'student_first_name')]",
    Actions = firstNameEntryActions
};

var courseEntryActions = new[]
{
    new ActionRule { ActionType = WebPlugins.NavigateBack }
};
var courseEntry = new ContentEntry
{
    Key = "Course",
    ElementToActOn = "//tbody/tr/td[1]",
    Actions = courseEntryActions
};

var extraction = new ExtractionRule
{
    RootElementToExtractFrom = "//tbody/tr",
    ElementsToExtract = new[] { firstNameEntry, courseEntry }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromDom"
}

# extraction rule
first_name_entry_actions = [
    {
        "actionType": "Click",
        "elementToActOn": "Details",
        "locator": "LinkText"
    }
]
first_name_entry = {
    "key": "FirstName",
    "elementToActOn": ".//td[contains(@id,'student_first_name')]",
    "actions": first_name_entry_actions
}

course_entry_actions = [
    {
        "actionType": "NavigateBack"
    }
]
course_entry = {
    "key": "Course",
    "elementToActOn": "//tbody/tr/td[1]",
    "actions": course_entry_actions
}

extraction = {
    "rootElementToExtractFrom": "//tbody/tr",
    "elementsToExtract": [
        first_name_entry,
        course_entry
    ]
}
```

#### _Java Script_
```js
// action rule
var actionRule = {
    actionType: "ExtractFromDom"
}

// extraction rule
var firstNameEntryActions = [
    {
        actionType: "Click",
        elementToActOn: "Details",
        locator: "LinkText"
    }
]
var firstNameEntry = {
    key: "FirstName",
    elementToActOn: ".//td[contains(@id,'student_first_name')]",
    actions: firstNameEntryActions
}

var courseEntryActions = [
    {
        actionType: "NavigateBack"
    }
]
var courseEntry = {
    key: "Course",
    elementToActOn: "//tbody/tr/td[1]",
    actions: courseEntryActions
}

var extraction = {
    rootElementToExtractFrom: "//tbody/tr",
    elementsToExtract: [
        firstNameEntry,
        courseEntry
    ]
}
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule().setActionType("ExtractFromDom");

// extraction rule
ActionRule firstNameEntryActions = new ActionRule()
        .setActionType("Click").setElementToActOn("Details").setLocator("LinkText"));

ContentEntry firstNameEntry = new ContentEntry()
        .setKey("FirstName")
        .setElementToActOn(".//td[contains(@id,'student_first_name')]")
        .setActions(firstNameEntryActions);

ActionRule courseEntryActions = new ActionRule().setActionType("NavigateBack");

ContentEntry courseEntry = new ContentEntry()
        .setKey("Course")
        .setElementToActOn("//tbody/tr/td[1]")
        .setActions(courseEntryActions);

ExtractionRule extraction = new ExtractionRule()
        .setRootElementToExtractFrom("//tbody/tr")
        .setElementsToExtract(firstNameEntry, courseEntry);
```

***

### _Example no. 6_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` and ```First Course``` from ```Details``` page, into a table with ```FirstName``` column.

> This sample includes sub actions under ```ContentEntry``` without de-stale the elements once switching back.

#### _Action Rule (JSON)_
```js
// action rule
{
    "actionType": "ExtractFromDom"
}

// extraction rule
{
    "rootElementToExtractFrom": "//tbody/tr",
    "elementsToExtract": [
        {
            "key": "FirstName",
            "elementToActOn": ".//td[contains(@id,'student_first_name')]"
            "actions": [
                {
                    "actionType": "GoToUrl",
                    "argument": "{{$ --blank}}",
                    "elementAttributeToActOn": "href",
                    "elementToActOn": "Details",
                    "locator": "LinkText"
                },
                {
                    "actionType": "SwitchToWindow",
                    "argument": "1"
                }
            ]
        },
        {
            "key": "Course",
            "elementToActOn": "//tbody/tr/td[1]",
            "actions": [
                {
                    "actionType": "CloseAllChildWindows"
                }
            ]            
        }
    ]
}
```

#### _Rhino Literal_
```
extract from dom on {//tbody/tr}
    < column {FirstName} take {ht.//td[contains(@id,'student_first_name')]ml}
          > go to url {{$ --blank}} take {Details} using {link text} from {href}
          > switch to window {1}
    < column {Course} take {"//tbody/tr/td[1]"}
          > close all child windows
```

#### _CSharp_
```csharp
// action rule
var actionRule = new ActionRule
{
    ActionType = CommonPlugins.ExtractFromDom
};

// extraction rule
var firstNameEntryActions = new[]
{
    new ActionRule
    {
        ActionType = WebPlugins.GoToUrl,
        Argument = "{{$ --blank}}",
        ElementToActOn = "Details",
        ElementAttributeToActOn = "href",
        Locator = LocatorType.LinkText
    },
    new ActionRule
    {
        ActionType = WebPlugins.SwitchToWindow,
        Argument = "1"
    }
};
var firstNameEntry = new ContentEntry
{
    Key = "FirstName",
    ElementToActOn = ".//td[contains(@id,'student_first_name')]",
    Actions = firstNameEntryActions
};

var courseEntryActions = new[]
{
    new ActionRule { ActionType = WebPlugins.CloseAllChildWindows }
};
var courseEntry = new ContentEntry
{
    Key = "Course",
    ElementToActOn = "//tbody/tr/td[1]",
    Actions = courseEntryActions
};

var extraction = new ExtractionRule
{
    RootElementToExtractFrom = "//tbody/tr",
    ElementsToExtract = new[] { firstNameEntry, courseEntry }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "actionType": "ExtractFromDom"
}

# extraction rule
first_name_entry_actions = [
    {
        "actionType": "GoToUrl",
        "argument": "{{$ --blank}}",
        "elementAttributeToActOn": "href",
        "elementToActOn": "Details",
        "locator": "LinkText"
    },
    {
        "actionType": "SwitchToWindow",
        "argument": "1"
    }
]
first_name_entry = {
    "key": "FirstName",
    "elementToActOn": ".//td[contains(@id,'student_first_name')]",
    "actions": first_name_entry_actions
}

course_entry_actions = [
    {
        "actionType": "CloseAllChildWindows"
    }
]
course_entry = {
    "key": "Course",
    "elementToActOn": "//tbody/tr/td[1]",
    "actions": course_entry_actions
}

extraction = {
    "rootElementToExtractFrom": "//tbody/tr",
    "elementsToExtract": [
        first_name_entry,
        course_entry
    ]
}
```

#### _Java Script_
```js
// action rule
var actionRule = {
    actionType: "ExtractFromDom"
}

// extraction rule
var firstNameEntryActions = [
    {
        actionType: "GoToUrl",
        argument: "{{$ --blank}}",
        elementAttributeToActOn: "href",
        elementToActOn: "Details",
        locator: "LinkText"
    },
    {
        actionType: "SwitchToWindow",
        argument: "1"
    }
]
var firstNameEntry = {
    key: "FirstName",
    elementToActOn: ".//td[contains(@id,'student_first_name')]",
    actions: firstNameEntryActions
}

var courseEntryActions = [
    {
        actionType: "CloseAllChildWindows"
    }
]
var courseEntry = {
    key: "Course",
    elementToActOn: "//tbody/tr/td[1]",
    actions: courseEntryActions
}

var extraction = {
    rootElementToExtractFrom: "//tbody/tr",
    elementsToExtract: [
        firstNameEntry,
        courseEntry
    ]
}
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule().setActionType("ExtractFromDom");

// extraction rule
ActionRule firstNameEntryActions1 = new ActionRule()
        .setActionType("GoToUrl")
        .setArgument("{{$ --blank}}")
        .setElementToActOn("Details")
        .setElementAttributeToActOn("href")
        .setLocator("LinkText"));

ActionRule firstNameEntryActions2 = new ActionRule()
        .setActionType("SwitchToWindow").setArgument("1"));   

ContentEntry firstNameEntry = new ContentEntry()
        .setKey("FirstName")
        .setElementToActOn(".//td[contains(@id,'student_first_name')]")
        .setActions(firstNameEntryActions1, firstNameEntryActions2);

ActionRule courseEntryActions = new ActionRule().setActionType("CloseAllChildWindows");

ContentEntry courseEntry = new ContentEntry()
        .setKey("Course")
        .setElementToActOn("//tbody/tr/td[1]")
        .setActions(courseEntryActions);

ExtractionRule extraction = new ExtractionRule()
        .setRootElementToExtractFrom("//tbody/tr")
        .setElementsToExtract(firstNameEntry, courseEntry);
```