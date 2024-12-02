*upcoming features of version 2.33.0:*

### Extract Type

moves selected type to a new file and tries to update imports of affected modules accordingly.

![20241202_ExtractTypePoint](https://github.com/user-attachments/assets/d1f28067-fb93-430f-9aaf-2a4f920ea58e)

* works on all types that are not the main type of your current module. 
* to activate place cursor on type's name and press `Ctrl+.` or click on light bulb and then select "Extract type `<typename>` to `<typename>`.hx" (use `Ctrl+Enter` to preview).
* refactor option is unavailable when target file name is already taken.

use `Ctrl+Enter` to preview changes

### Extract Interface

generates an interface using current class as template. extract interface always uses "I`<classname>`" for interface name and will always generate them in "I`<classname>`.hx".

![20241202_ExtractInterfacePoint](https://github.com/user-attachments/assets/4e5f4e54-47a6-4da7-9885-15a23891d138)

* works on all classes and will extract all public fields along with their doc comments, parameters, parameter type hints and return type hint.
* to activate place cursor on class name and press `Ctrl+.` or click on light bulb and then select "Extract interface from `<classname>` to I`<classname>`.hx" (use `Ctrl+Enter` to preview).
* refactor option is unavailable when target file name is already taken.

### Extract Method

extracts a piece of code into a new function, placed directly below current field. extracted code will always use "`<fieldname>`Extract" as name for extracted code, unless you extract a named local function.

![20241202_ExtractMethodInit](https://github.com/user-attachments/assets/782c243c-6cb2-48f3-a0d2-ed885eb67854)

* works in many different situations, might resort to using `haxe.ds.Option` when needing to return two or more values or pieces of information.
* to activate select a section of your code and press `Ctrl+.` or click on light bulb and then select "Extract method as `<fieldname>Extract`" (use `Ctrl+Enter` to preview).
* refactor option is unavailable when selected code starts and ends in two different scopes.

### Extract Constructor Parameters

extracts constructor parameters as fields and adds assignments to constructor. 

![20241202_ExtractConstructorParams](https://github.com/user-attachments/assets/ad5e7780-d708-4a45-8819-d299646b6de9)

* works on constructors with parameters and will extract any parameter that isn't already a field and isn't used in a super call.
* to activate place cursor on `new` and press `Ctrl+.` or click on light bulb and then select "Extract Constructor Params" (use `Ctrl+Enter` to preview).
* refactor option is unavailable when there are no parameters or when all parameters are either used in a super call or are fields already.


