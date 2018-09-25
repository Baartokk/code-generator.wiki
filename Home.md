Welcome to the code-generator wiki!

# What it does
The script generates multiple random codes in a given format, prints them and saves them as a file.

# How to use
These variables should be edited:
* **codeTemplate** - template for generated codes, each 'X' will be replaced with random character (other characters won't be changed and stay as they are)
* **noOfCodes** - how many codes will be generated
* **chars** - what characters can be used in generated code
* **excludedChars** - what characters included in _chars_ will be excluded during code generation (e.g. in case _chars_ variable contains of pre-defined char sets like _string.ascii_uppercase_ etc.)
* **fileName** and **fileFormat** - name and format of an output file