## Content
* [Examples: _**SQL Server**_](#examples-SQL-Server)
* [Examples: _**CSV**_](#examples-CSV)
* [Examples: _**JSON**_](#examples-JSON)
* [Examples: _**XML**_](#examples-XML)
* [Examples: _**Rest API**_](#examples-Rest-API)

## Examples: _SQL Server_
### _Example no. 1_
Extracts inner text of all root elements and save it to SQL Server. The saving will be done when the extraction rule execution completed.
> If the database or repository does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "FooTable"
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.SQLServer,
        Source = @"Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        Repository = "FooTable"
    },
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
    DataSource = new
    {
        Type = "SQLServer",
        Source = @"Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        Repository = "FooTable"
    },    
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
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "FooTable"
    },    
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
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "FooTable"
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "SQLServer")
            .setSource(source: "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True")
            .setRepository(repository: "FooTable"))
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

### _Example no. 2_
Extracts inner text of all root elements and save it to SQL Server. The saving will be done when the content entry execution completed.
> If the database or repository does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "FooTable",
        "writePerEntity": true
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.SQLServer,
        Source = @"Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        Repository = "FooTable",
        WritePerEntity = true
    },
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
    DataSource = new
    {
        Type = "SQLServer",
        Source = @"Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        Repository = "FooTable",
        WritePerEntity = true
    },    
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
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "FooTable",
        "writePerEntity": True
    },    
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
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "FooTable",
        "writePerEntity": true
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "SQLServer")
            .setSource(source: "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True")
            .setRepository(repository: "FooTable"))
            .setWritePerEntity(isPerEntry: true)
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

## Examples: _CSV_
### _Example no. 1_
Extracts inner text of all root elements and save it a CSV file. The saving will be done when the extraction rule execution completed.
> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "CSV",
        "source": "Data/foo.csv"
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.CSV,
        Source = "Data/foo.csv"
    },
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
    DataSource = new
    {
        Type = "CSV",
        Source = "Data/foo.csv"
    },    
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
    "dataSource": {
        "type": "CSV",
        "source": "Data/foo.csv"
    },    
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
    "dataSource": {
        "type": "CSV",
        "source": "Data/foo.csv"
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "CSV")
            .setSource(source: "Data/foo.csv")
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

### _Example no. 2_
Extracts inner text of all root elements and save it a CSV file. The saving will be done when the content entry execution completed.
> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "CSV",
        "source": "Data/foo.csv",
        "writePerEntity": true
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.CSV,
        Source = "Data/foo.csv",
        WritePerEntity = true
    },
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
    DataSource = new
    {
        Type = "CSV",
        Source = "Data/foo.csv",
        WritePerEntity = true
    },    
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
    "dataSource": {
        "type": "CSV",
        "source": "Data/foo.csv",
        "writePerEntity": True
    },    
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
    "dataSource": {
        "type": "CSV",
        "source": "Data/foo.csv",
        "writePerEntity": true
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "CSV")
            .setSource(source: "Data/foo.csv")
            .setWritePerEntity(isPerEntry: true)
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

## Examples: _JSON_
### _Example no. 1_
Extracts inner text of all root elements and save it a JSON file. The saving will be done when the extraction rule execution completed.
> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "JSON",
        "source": "Data/foo.json"
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.JSON,
        Source = "Data/foo.json"
    },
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
    DataSource = new
    {
        Type = "CSV",
        Source = "Data/foo.json"
    },    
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
    "dataSource": {
        "type": "JSON",
        "source": "Data/foo.json"
    },    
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
    "dataSource": {
        "type": "JSON",
        "source": "Data/json.json"
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "JSON")
            .setSource(source: "Data/json.json")
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

### _Example no. 2_
Extracts inner text of all root elements and save it a JSON file. The saving will be done when the content entry execution completed.
> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "JSON",
        "source": "Data/foo.json",
        "writePerEntity": true
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.JSON,
        Source = "Data/foo.json",
        WritePerEntity = true
    },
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
    DataSource = new
    {
        Type = "JSON",
        Source = "Data/foo.json",
        WritePerEntity = true
    },    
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
    "dataSource": {
        "type": "JSON",
        "source": "Data/foo.json",
        "writePerEntity": True
    },    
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
    "dataSource": {
        "type": "JSON",
        "source": "Data/json.json",
        "writePerEntity": true
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "JSON")
            .setSource(source: "Data/json.json")
            .setWritePerEntity(isPerEntry: true)
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

## Examples: _XML_
### _Example no. 1_
Extracts inner text of all root elements and save it a XML file. The saving will be done when the extraction rule execution completed.
> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "XML",
        "source": "Data/foo.xml"
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.XML,
        Source = "Data/foo.xml"
    },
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
    DataSource = new
    {
        Type = "XML",
        Source = "Data/foo.xml"
    },    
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
    "dataSource": {
        "type": "XML",
        "source": "Data/foo.xml"
    },    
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
    "dataSource": {
        "type": "XML",
        "source": "Data/json.xml"
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "XML")
            .setSource(source: "Data/json.xml")
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

### _Example no. 2_
Extracts inner text of all root elements and save it a XML file. The saving will be done when the content entry execution completed.
> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "XML",
        "source": "Data/foo.xml",
        "writePerEntity": true
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.XML,
        Source = "Data/foo.xml",
        WritePerEntity = true
    },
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
    DataSource = new
    {
        Type = "XML",
        Source = "Data/foo.xml",
        WritePerEntity = true
    },    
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
    "dataSource": {
        "type": "XML",
        "source": "Data/foo.xml",
        "writePerEntity": True
    },    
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
    "dataSource": {
        "type": "XML",
        "source": "Data/json.xml",
        "writePerEntity": true
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "XML")
            .setSource(source: "Data/json.xml")
            .setWritePerEntity(isPerEntry: true)
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

## Examples: _Rest API_
### _Example no. 1_
Extracts inner text of all root elements and send it to a Rest API using HTTP post. The saving will be done when the extraction rule execution completed.
> Authentication will be basic using the following formats.
> 1. ```http:\\[user]:[password]@foo-bar.io\data```
> 2. ```https:\\[user]:[password]@foo-bar.io\data```
> 3. ```http:\\www.[user]:[password]@foo-bar.io\data```
> 4. ```https:\\www.[user]:[password]@foo-bar.io\data```
> 5. ```http:\\www.@foo-bar.io\data``` - no authentication
> 6. ```https:\\www.@foo-bar.io\data``` - no authentication

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "RestApi",
        "source": "http:\\\\www.@foo-bar.io\\data"
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.RestApi,
        Source = "http:\\\\www.@foo-bar.io\\data"
    },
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
    DataSource = new
    {
        Type = "RestApi",
        Source = "http:\\\\www.@foo-bar.io\\data"
    },    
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
    "dataSource": {
        "type": "RestApi",
        "source": "http:\\\\www.@foo-bar.io\\data"
    },    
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
    "dataSource": {
        "type": "RestApi",
        "source": "http:\\\\www.@foo-bar.io\\data"
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "RestApi")
            .setSource(source: "http:\\\\www.@foo-bar.io\\data")
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```

***

### _Example no. 2_
Extracts inner text of all root elements and send it to a Rest API using HTTP post. The saving will be done when the content entry execution completed..
> Authentication will be basic using the following formats.
> 1. ```http:\\[user]:[password]@foo-bar.io\data```
> 2. ```https:\\[user]:[password]@foo-bar.io\data```
> 3. ```http:\\www.[user]:[password]@foo-bar.io\data```
> 4. ```https:\\www.[user]:[password]@foo-bar.io\data```
> 5. ```http:\\www.@foo-bar.io\data``` - no authentication
> 6. ```https:\\www.@foo-bar.io\data``` - no authentication

#### _Action Rule, Extraction Rule (JSON)_
```js
{
    "actionType": "ExtractFromSource",
}
```
```js
{
    "dataSource": {
        "type": "RestApi",
        "source": "http:\\\\www.@foo-bar.io\\data",
        "writePerEntity": true
    },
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
    DataSource = new DataSource
    {
        Type = DataSourceType.RestApi,
        Source = "http:\\\\www.@foo-bar.io\\data",
        WritePerEntity = true
    },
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
    DataSource = new
    {
        Type = "RestApi",
        Source = "http:\\\\www.@foo-bar.io\\data",
        WritePerEntity = true
    },    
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
    "dataSource": {
        "type": "RestApi",
        "source": "http:\\\\www.@foo-bar.io\\data",
        "writePerEntity": True
    },    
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
    "dataSource": {
        "type": "RestApi",
        "source": "http:\\\\www.@foo-bar.io\\data",
        "writePerEntity": true
    },    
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
    .setDataSource(dataSource: new DataSource()
            .setType(type: "RestApi")
            .setSource(source: "http:\\\\www.@foo-bar.io\\data")
            .setWritePerEntity(isPerEntry: true)
    .setPageSource(true)
    .setRootElementToExtractFrom(onElement: "//div")
    .addElementToExtract(new ContentEntry(key: "data"));
```