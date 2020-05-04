## Content
* [Examples: _**SQL Server**_](#examples-SQL-Server)
* [Examples: _**CSV**_](#examples-CSV)
* [Examples: _**JSON**_](#examples-JSON)
* [Examples: _**XML**_](#examples-XML)
* [Examples: _**Rest API**_](#examples-Rest-API)

## Examples: _SQL Server_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and save it to SQL Server. The saving will be done when the extraction rule execution completed.

> If the database or repository does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromDom"
}

// extraction rule
{
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "StudentsTable"
    }    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save {StudentsTable} on {Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True} using {SQLServer}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.SQLServer,
        Source = @"Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        Repository = "StudentsTable"
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "StudentsTable"
    },    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    action: "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "SQLServer",
        source: "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        repository: "StudentsTable"
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction(action: "ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("SQLServer")
            .setSource("Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True")
            .setRepository("StudentsTable"))
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and save it to SQL Server. The saving will be done when the content entry execution completed.

> If the database or repository does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromDom"
}

// extraction rule
{
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "StudentsTable",
        "writePerEntry": true
    }    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save {{$ --repository:StudentsTable --write_per_entry}} on {Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True} using {SQLServer}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.SQLServer,
        Source = @"Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        Repository = "StudentsTable",
        WritePerEntry = true
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "SQLServer",
        "source": "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        "repository": "StudentsTable",
        "writePerEntry": True
    },    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    action: "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "SQLServer",
        source: "Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True",
        repository: "StudentsTable",
        writePerEntry: true
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction(action: "ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("SQLServer")
            .setSource("Data Source=.\\SQLEXPRESS;Initial Catalog=FooDatabase;Integrated Security=True")
            .setRepository("StudentsTable"))
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```

## Examples: _CSV_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and save it a CSV file. The saving will be done when the extraction rule execution completed.

> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromDom"
}

// extraction rule
{
    "dataSource": {
        "type": "CSV",
        "source": "Data/StudentsTable.csv"
    }    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save on {Data/StudentsTable.csv} using {csv}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.CSV,
        Source = "Data/StudentsTable.csv"
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "CSV",
        "source": "Data/StudentsTable.csv"
    },    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    action: "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "CSV",
        source: "Data/StudentsTable.csv"
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction(action: "ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("CSV")
            .setSource("Data/StudentsTable.csv"))
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and save it to a CSV file. The saving will be done when the content entry execution completed.

> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromDom"
}

// extraction rule
{
    "dataSource": {
        "type": "CSV",
        "source": "Data/StudentsTable.csv",
        "writePerEntry": true
    }    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save {{$ --write_per_entry}} on {Data/StudentsTable.csv} using {csv}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.CSV,
        Source = "Data/StudentsTable.csv",
        WritePerEntry = true
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "CSV",
        "source": "Data/StudentsTable.csv",
        "writePerEntry": True
    },    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    action: "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "CSV",
        source: "Data/StudentsTable.csv",
        writePerEntry: true
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction(action: "ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("CSV")
            .setSource("Data/StudentsTable.csv"))
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```

## Examples: _JSON_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and save it a JSON file. The saving will be done when the extraction rule execution completed.

> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromDom"
}

// extraction rule
{
    "dataSource": {
        "type": "JSON",
        "source": "Data/StudentsTable.json"
    }    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save on {Data/StudentsTable.json} using {json}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.JSON,
        Source = "Data/StudentsTable.json"
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "JSON",
        "source": "Data/StudentsTable.json"
    },    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    action: "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "JSON",
        source: "Data/StudentsTable.json"
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction(action: "ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("JSON")
            .setSource("Data/StudentsTable.json"))
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and save it to a JSON file. The saving will be done when the content entry execution completed.

> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromDom"
}

// extraction rule
{
    "dataSource": {
        "type": "JSON",
        "source": "Data/StudentsTable.json",
        "writePerEntry": true
    }    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save {{$ --write_per_entry}} on {Data/StudentsTable.json} using {json}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.JSON,
        Source = "Data/StudentsTable.json",
        WritePerEntry = true
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "JSON",
        "source": "Data/StudentsTable.json",
        "writePerEntry": True
    },    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    action: "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "JSON",
        source: "Data/StudentsTable.json",
        writePerEntry: true
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction(action: "ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("JSON")
            .setSource("Data/StudentsTable.json"))
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```

## Examples: _XML_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and save it to XML file. The saving will be done when the extraction rule execution completed.

> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromDom"
}

// extraction rule
{
    "dataSource": {
        "type": "XML",
        "source": "Data/StudentsTable.xml"
    }    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save on {Data/StudentsTable.xml} using {xml}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.XML,
        Source = "Data/StudentsTable.xml"
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "XML",
        "source": "Data/StudentsTable.xml"
    },    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    action: "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "XML",
        source: "Data/StudentsTable.xml"
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction(action: "ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("XML")
            .setSource("Data/StudentsTable.xml"))
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and save it to XML file. The saving will be done when the content entry execution completed.

> If the file or folder(s) does not exists, Gravity will create them, otherwise will append to them.

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromDom"
}

// extraction rule
{
    "dataSource": {
        "type": "XML",
        "source": "Data/StudentsTable.xml",
        "writePerEntry": true
    }    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save {{$ --write_per_entry}} on {Data/StudentsTable.xml} using {xml}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.XML,
        Source = "Data/StudentsTable.xml",
        WritePerEntry = true
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "XML",
        "source": "Data/StudentsTable.xml",
        "writePerEntry": True
    },    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    action: "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "XML",
        source: "Data/StudentsTable.xml",
        writePerEntry: true
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction(action: "ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("XML")
            .setSource("Data/StudentsTable.xml"))
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```

## Examples: _Rest API_
### _Example no. 1_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and send it to a Rest API using HTTP post. The saving will be done when the extraction rule execution completed.

> Authentication will be basic using the following formats.
> 1. ```http://[user]:[password]@foo-bar.io/data```
> 2. ```https://[user]:[password]@foo-bar.io/data```
> 3. ```http://www.[user]:[password]@foo-bar.io/data```
> 4. ```https://www.[user]:[password]@foo-bar.io/data```
> 5. ```http://www.foo-bar.io/data``` - no authentication
> 6. ```https://www.foo-bar.io/data``` - no authentication

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromDom"
}

// extraction rule
{
    "dataSource": {
        "type": "RestApi",
        "source": "http://www.@foo-bar.io/data"
    }    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save on {http://www.@foo-bar.io/data} using {RestApi}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.RestApi,
        Source = "http://www.@foo-bar.io/data"
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "RestApi",
        "source": "http://www.@foo-bar.io/data"
    },
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "action": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "RestApi",
        source: "http://www.@foo-bar.io/data"
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction("ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("RestApi")
            .setSource("http://www.@foo-bar.io/data")
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```

***

### _Example no. 2_
Can be tested on
* https://gravitymvctestapplication.azurewebsites.net/Student

Extract all students ```First Name``` into a table with ```FirstName``` column and send it to a Rest API using HTTP post. The saving will be done when the content entry execution completed.

> Authentication will be basic using the following formats.
> 1. ```http://[user]:[password]@foo-bar.io/data```
> 2. ```https://[user]:[password]@foo-bar.io/data```
> 3. ```http://www.[user]:[password]@foo-bar.io/data```
> 4. ```https://www.[user]:[password]@foo-bar.io/data```
> 5. ```http://www.foo-bar.io/data``` - no authentication
> 6. ```https://www.foo-bar.io/data``` - no authentication

#### _Action Rule, Extraction Rule (JSON)_
```js
// action rule
{
    "action": "ExtractFromSource",
}

// extraction rule
{
    "dataSource": {
        "type": "RestApi",
        "source": "http://www.@foo-bar.io/data",
        "writePerEntity": true
    },
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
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
    < save {{$ --write_per_entry}} on {http://www.@foo-bar.io/data} using {RestApi}
```

#### _CSharp_
```csharp
// action rule - option no.1
var actionRule = new ActionRule
{
    Action = Plugins.ExtractFromSource
};

// extraction rule - option no.1
var extractionRule = new ExtractionRule
{
    DataSource = new DataSource
    {
        Type = DataSourceTypes.RestApi,
        Source = "http://www.@foo-bar.io/data",
        WritePerEntity = true
    },
    RootElementToExtractFrom = "//td[contains(@id,'student_first_name')]",
    OnElements = new ContentEntry[]
    {
        new ContentEntry
        { 
            Key = "FirstName"
        }
    }
};
```

#### _Python_
```python
# action rule
action_rule = {
    "action": "ExtractFromSource"
}

# extraction rule
extraction_rule = {
    "dataSource": {
        "type": "RestApi",
        "source": "http://www.@foo-bar.io/data",
        "writePerEntity": True
    },    
    "rootElementToExtractFrom": "//td[contains(@id,'student_first_name')]",
    "onElements": [
        { 
            "key": "FirstName" 
        }
    ]
}
```

#### _Java Script_
```js
// action rule
action_rule = {
    "action": "ExtractFromSource"
};

// extraction rule
extraction_rule = {
    dataSource: {
        type: "RestApi",
        source: "http://www.@foo-bar.io/data",
        writePerEntity: true
    },    
    rootElementToExtractFrom: "//td[contains(@id,'student_first_name')]",
    onElements: [
        { 
            key: "FirstName"
        }
    ]
};
```

#### _Java_
```java
// action rule
ActionRule actionRule = new ActionRule()
    .setAction("ExtractFromSource");

// extration rule
ExtractionRule extractionRule = new ExtractionRule()
    .setDataSource(new DataSource()
            .setType("RestApi")
            .setSource("http://www.@foo-bar.io/data")
            .setWritePerEntity(true)
    .setOnRootElements("//td[contains(@id,'student_first_name')]")
    .addElementToExtract(new ContentEntry("FirstName"));
```