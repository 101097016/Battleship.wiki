# .NET Coding Standard

## Naming Conventions

* **PascalCase** for class names and method names.
* **camelCase** for method arguments and local variables.
* Use singular names for enums eg. (Red, Green, Blue...)
* Use predefined type names like string, int and bool instead of system type names like Int16, Single, Uint64 etc.
* Use nouns or noun phrases to name a class. (If we are gong to be using classes)
* The only abbreviations that should be used are ones that are common like Id, Xml, Ftp etc.  

**Do not** use caps for constants or readonly variables.  
**Do not** use underscores in identifiers except for prefixing private static variables.  
**Do not** suffix enum names with "Enum" eg. instead of doing "public enum CoinEnum" do "public enum Coin"
## Layout Conventions

* Write only one statement per line.
* Write only one declaration per line.
* Always use curly brackets on a new line.
* If continuation lines are not indented automatically, indent them by one tab stop.
* Add at least one blank line between method definitions and property definitions.
* Do vertically align the curly brackets.
* Declare all member variables at the top of the class, with static variables at the very top. (If we are going to be using classes)  
* Use parenthesis to make clauses in an expression apparent:  
    `if ((val1 > val2) && (val1 > val3))`  
    `{`  
    `}`

## Commenting Conventions

* Place comments on a separate line, not at the end of a line of code.
* Begin comment text with an uppercase letter.
* End comment text with a period.
* Insert one space between the comment delimiter (//) and the comment text.

## && and || Operators

* Use && and || operators rather than & and | to avoid exceptions.

Why: Because they are consistent with the Microsoft's .NET Framework and easy to read.

### References
http://www.dofactory.com/reference/csharp-coding-standards  
https://msdn.microsoft.com/en-us/library/ff926074.aspx