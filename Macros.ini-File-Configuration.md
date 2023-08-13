## Details
Macros.ini is a file located in `%localappdata%\PowerToysMacros\` that defines Macros to be used. They can be executed using `macro:MacroName additional data here` in PowerToys Run.

## Macro Overview
```
[MacroName]
Type=
Verb=
Data=
RunAfter=
```

## Types Overview
Type|Description|Added|Modified
----|----|----|-----
Command|Executes a Command defined in `Data`, the same as `Win+R`|0.1.0.0|0.3.0.0
RawText|Inputs Plaintext defined in `Data`|0.2.0.0|-
SpecialText|Inputs [Formatted Text](https://www.autoitscript.com/autoit3/docs/appendix/SendKeys.htm) defined in `Data`|0.2.0.0|-

## Verbs Overview
### Verb is only used with the `Command` Type.
#### If not specified, the default verb for the file/command is used
Verb|Description|Added|Modified
----|----|----|-----
edit|Launches an editor and opens the document for editing.|0.3.0.0|-
find|Initiates a search starting from the specified directory.|0.3.0.0|-
open|Launches an application. If this file is not an executable file, its associated application is launched.|0.3.0.0|-
print|Prints the document file.|0.3.0.0|-
properties|Displays the object's properties.|0.3.0.0|-
runas|Launches an application as Administrator. User Account Control (UAC) will prompt the user for consent to run the application elevated or enter the credentials of an administrator account used to run the application.|0.3.0.0|-

## RunAfter Overview
RunAfter can be set to run multiple Macros in succession. The same parameters from PowerToys run will be sent to each Macro. In the Example below, `macro:SA Cat Pics` will search Google, Bing, and Yahoo for Cat Pics.

```
[SA]
Alias=SearchAll-G

[SearchAll-B]
Type=Command
Data=https://www.bing.com/search?q={0}
RunAfter=SearchAll-Y

[SearchAll-G]
Type=Command
Data=https://www.google.com/search?q={0}
RunAfter=SearchAll-B

[SearchAll-Y]
Type=Command
Data=https://search.yahoo.com/search?p={0}
```

## Restrictions
`{0}` by itself is not allowed. 