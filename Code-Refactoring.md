*upcoming features of version 2.33.0:*

### Extract Type

moves selected type to a new file and tries to update imports of affected modules accordingly. 

* works on all types that are not the main type of your current module. 
* to activate place cursor on type's name and press `Ctrl+.` or click on light bulb and then select "Extract type `<typename>` to `<typename>`.hx" (use `Ctrl+Enter` to preview).
* refactor option is unavailable when target file name is already taken.

use `Ctrl+Enter` to preview changes

### Extract Interface

generates an interface using current class as template. extract interface always uses "I`<classname>`" for interface name and will always generate them in "I`<classname>`.hx".

* works on all classes and will extract all public fields along with their doc comments, parameters, parameter type hints and return type hint.
* to activate place cursor on class name and press `Ctrl+.` or click on light bulb and then select "Extract interface from `<classname>` to I`<classname>`.hx" (use `Ctrl+Enter` to preview).
* refactor option is unavailable when target file name is already taken.

### Extract Method

extracts a piece of code into a new function, placed directly below current field. extracted code will always use "`<fieldname>`Extract" as name for extracted code, unless you extract a named local function.

* works in many different situations, might resort to using `haxe.ds.Option` when needing to return two or more values or pieces of information.
* to activate select a section of your code and press `Ctrl+.` or click on light bulb and then select "Extract method as `<fieldname>Extract`" (use `Ctrl+Enter` to preview).
* refactor option is unavailable when selected code starts and ends in two different scopes.

use `Ctrl+Enter` to preview changes

