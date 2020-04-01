## Description
Executes the extraction rules collection provided under this WebAutomation and return or populates the data collected. Due to the nature of this action, it _**supports only XPath locator**_. This action will executes the extraction on the _**page DOM**_.

> You must mark the extraction rule with ```PageSource = false;``` (default) in order for this plugin to collect your extractions.

> The page DOM is the ```HTML``` code received when the page is completely loaded in the client browser (what you get when inspect element).

## Scope
**Web**, **Mobile Web**, **Mobile Native**.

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