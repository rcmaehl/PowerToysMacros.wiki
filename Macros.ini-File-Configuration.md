## Details
Macros.ini is a file located in `%localappdata%\PowerToysMacros\` that defines Macros to be used. They can be executed using `macro:MacroName optional additional data here` in PowerToys Run. As of 0.4.0.0, It can be edited by running `macro:settings` in PowerToys Run.

## Macro Definition Template Fields
```
[MacroName]
Type=
Data=
RunAfter=
```

<!-- TODO: Convert to Field Availability Matrix, Create a Wiki Page for each Macro Type, and Add Overview information for each field as applicable for that Macro Type -->

Field|Description|Added|Last Modified
----|----|----|-----
[MacroName]|Spaceless Name of the Macro contained within `[` and `]`|0.1.0.0|-
Type|Macro Type. See [Type Overview](https://github.com/rcmaehl/PowerToysMacros/wiki/Macros.ini-File-Configuration#type-overview)|0.1.0.0|-
Data|Data is the Data to be Used depending on the [Macro Type](https://github.com/rcmaehl/PowerToysMacros/wiki/Macros.ini-File-Configuration#type-overview) specified|0.1.0.0|-
|||
Kind|Only used with `WaitFor` Macro Type. See [Kind Overview](https://github.com/rcmaehl/PowerToysMacros/wiki/Macros.ini-File-Configuration#kind-overview)|0.4.0.0|-
Mode|Only used with `RawText`, `SpecialText`, and `WaitFor` Macro Types. See [Mode Overview](https://github.com/rcmaehl/PowerToysMacros/wiki/Macros.ini-File-Configuration#mode-overview)|0.4.0.0|-
Receiver|Only used with `RawText` and `SpecialText` Macro Types. See [Receiver Overview](https://github.com/rcmaehl/PowerToysMacros/wiki/Macros.ini-File-Configuration#receiver-overview)|0.4.0.0|-
Verb|Only used with `Command` Macro Type. See [Verb Overview](https://github.com/rcmaehl/PowerToysMacros/wiki/Macros.ini-File-Configuration#verb-overview)|0.3.0.0|-
|||
RunAfter|`MacroName` with or without `[` and `]` to run after Completion|0.3.0.0|0.4.0.0

#### NOTE: As of 0.4.0.0, The `MacroName` of `Settings` is reserved for internal use.

## Data Overview
Data is the Data to be Used depending on the [Macro Type](https://github.com/rcmaehl/PowerToysMacros/wiki/Macros.ini-File-Configuration#type-overview) specified. Additional Data can be sent to the macro by defining it in PowerToys run.

By default, all Additional Data sent is set as `{0}`. Additionally, Specific Data can be selected using `{#}` in which `#` specifies which space-separated Data to use. Multiple Parts of Data can be returned using `{#...#}`. Data that does not exist returns an empty string.

### Receiving Additional Data
In this Example: `macro:g cute cat feet videos` has the following Data:
Value|Data
----|----
`{0}`|`cute cat feet videos`
`{1}`|`cute`
`{2}`|`cat`
`{3}`|`feet`
`{4}`|`videos`
`{5}`|Nothing
`{1...2}`|`cute cat`
`{1...4}`|`cute cat feet videos`
`{1...999}`|`cute cat feet videos`
`{3...4}`|`feet videos`
`{1...16777216}`|This will crash


#### NOTE: Setting Data to `{0}` by itself is not allowed

## Kind Overview
### Kind is used with `WaitFor` Macro Type.
Kind|Description|Added|Last Modified
----|----|----|----
Process|Waits for a Process to exist as defined in `Data`|0.4.0.0|-
Window|Waits for a Process to exist as defined in `Data`. Behavior can be adjusted using `Mode`. See [Mode Overview](https://github.com/rcmaehl/PowerToysMacros/wiki/Macros.ini-File-Configuration#mode-overview)|0.4.0.0|-

## Mode Overview
### Mode used with `RawText`, `SpecialText`, and `WaitFor` Macro Types
Mode|Description|Added|Last Modified
----|----|----|----
-4|Advanced mode (Case Insensitive). See [Window Titles and Text](https://www.autoitscript.com/autoit3/docs/intro/windowsadvanced.htm)|0.4.0.0|-
-3|Exact title match (Case Insensitive)|0.4.0.0|-
-2|Matches any substring in the title (Case Insensitive)|0.4.0.0|-
-1|Matches partial titles from the start (Case Insensitive)|0.4.0.0|-
|||
1|Matches partial titles from the start|0.4.0.0|-
2|Matches any substring in the title|0.4.0.0|-
3|Exact title match|0.4.0.0|-
4|Advanced mode. See [Window Titles and Text](https://www.autoitscript.com/autoit3/docs/intro/windowsadvanced.htm)|0.4.0.0|-

## Receiver Overview
### Receiver used with `RawText` and `SpecialText` Macro Types
Receiver can be set to activate a Window before RawText or SpecialText is sent. Behavior can be adjusted using `Mode`. See [Mode Overview](https://github.com/rcmaehl/PowerToysMacros/wiki/Macros.ini-File-Configuration#mode-overview)

## Type Overview
Type|Description|Added|Last Modified
----|----|----|-----
Command|Executes a Command defined in `Data`, the same as `Win+R`|0.1.0.0|0.3.0.0
RawText|Inputs Plaintext defined in `Data`|0.2.0.0|-
SpecialText|Inputs [Formatted Text](https://www.autoitscript.com/autoit3/docs/appendix/SendKeys.htm) defined in `Data`|0.2.0.0|-
WaitFor|Waits for a `Process` or `Window` as selected using `Kind` field|0.4.0.0|-

## Verb Overview
### Verb is only used with the `Command` Type.
#### If not specified, the default verb for the file/command is used
Verb|Description|Added|Last Modified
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