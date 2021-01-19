# Language Editor Dev Mode
While the language editor is primarily used for translating formats, you cannot translate something that hasn't been created yet!
That is what the developer mode is intended for. In developer mode, you can create string nodes, define their key and default value, group them, automatically assign version id's etc.
Since the format file is json, you could also create the entire format by hand in a text editor (like we did before, when we still used xml), but using devmode is for most cases a lot easier and requires less button clicks to do something.

## The JSON format
In case you are not very fond of the devmode, that's ok! Here is how the Json is structured:

### Header
the top level data for the json contains as follows:
```
{
 "Name": "Test Name"
 "DefaultLanguage": "Klingon"
 "Versions": [
   "1.0.0.0",
   "1.0.0.4",
   ...
 ]
 "ChildNodes": [
 ...
 ]
}
```
- **Name**: The format key. It is used to check if a language file belongs to the format
- **DefaultLanguage**: The language in which the format was written
- **Versions**: Used for version differences. In this case, **1.0.0.0** would have the **version index 0**, **1.0.0.4** the index **1** and so on.
- **ChildNodes**: The tip of the node hierarchy. An array of nodes

### The nodes
There are 2 types of nodes:

#### String nodes
A string node is the fundamental building block of a format, as they will end up in the language files.
They store 4 values:
```
{
 "Name": "Stringnode"
 "Description": "A simple string node!"
 "DefaultValue": "text"
 "VersionID":  1
}
```
- **Name**: The strings key
- **Description**: A description of what the text is, to help translate
- **DefaultValue**: the default text (in the default language)
- **VersionID**: A lookup index for the version, to see when this node was created or last edited. Leaving it out will default to 0

#### Parent Node
A Parents node purpose is to host more parent nodes and string nodes.
```
{
 "Name": "Stringnode"
 "Description": "A simple string node!"
 "ChildNodes": [
  ...
 ]
}
- **Name**: Name of the parent
- **Description**: A description of what the parent contains
- **ChildNodes**: The nodes that the parent node hosts
```