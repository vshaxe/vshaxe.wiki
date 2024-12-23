*upcoming features of version 2.33.0:*

### Extract Type

moves selected type to a new file and tries to update imports of affected modules accordingly.

![20241202_ExtractTypePoint](https://github.com/user-attachments/assets/d1f28067-fb93-430f-9aaf-2a4f920ea58e)

* works on all types that are not the main type of your current module. 
* to activate place cursor on type's name and press <kbd>Ctrl</kbd>+<kbd>.</kbd> or click on light bulb and then select "Extract type `<typename>` to `<typename>`.hx" (use <kbd>Ctrl</kbd>+<kbd>Enter</kbd> to preview).
* refactor option is unavailable when target file name is already taken.

use `Ctrl+Enter` to preview changes

### Extract Interface

generates an interface using current class as template. extract interface always uses "I`<classname>`" for interface name and will always generate them in "I`<classname>`.hx".

![20241202_ExtractInterfacePoint](https://github.com/user-attachments/assets/4e5f4e54-47a6-4da7-9885-15a23891d138)

* works on all classes and will extract all public fields along with their doc comments, parameters, parameter type hints and return type hint.
* to activate place cursor on class name and press <kbd>Ctrl</kbd>+<kbd>.</kbd> or click on light bulb and then select "Extract interface from `<classname>` to I`<classname>`.hx" (use <kbd>Ctrl</kbd>+<kbd>Enter</kbd> to preview).
* refactor option is unavailable when target file name is already taken.

### Extract Method

extracts a piece of code into a new function, placed directly below current field. extracted code will always use "`<fieldname>`Extract" as name for extracted code, unless you extract a named local function.

![20241202_ExtractMethodInit](https://github.com/user-attachments/assets/782c243c-6cb2-48f3-a0d2-ed885eb67854)

* works in many different situations, might resort to using `haxe.ds.Option` when needing to return two or more values or pieces of information.
* to activate select a section of your code and press <kbd>Ctrl</kbd>+<kbd>.</kbd> or click on light bulb and then select "Extract method as `<fieldname>Extract`" (use <kbd>Ctrl</kbd>+<kbd>Enter</kbd> to preview).
* refactor option is unavailable when selected code starts and ends in two different scopes.

### Extract Constructor Parameters

extracts constructor parameters as fields and adds assignments to constructor. refactor module offers the option to extract parameters either as `var` or as `final` fields.

![20241203_ExtractConstructorParamsAndVarsToFinals](https://github.com/user-attachments/assets/c0a3084a-3bd7-41e0-bfe9-a436553c3768)

* works on constructors with parameters and will extract any parameter that isn't already a field and isn't used in a super call.
* to activate place cursor on `new` and press <kbd>Ctrl</kbd>+<kbd>.</kbd> or click on light bulb and then select "Extract Constructor Params as var" or "Extract Constructor Params as final" (use <kbd>Ctrl</kbd>+<kbd>Enter</kbd> to preview).
* refactor option is unavailable when there are no parameters or when all parameters are either used in a super call or are fields already.


### Rewrite Vars to Finals / Rewrite Finals to Vars

rewrites all variables in selection to `var` or `final` depending on which rewrite module was selected.

(see "Extract Constructor Parameters" section for demo)

* works anywhere in file and will change any variable in selected range
* to activate select a range of code and press <kbd>Ctrl</kbd>+<kbd>.</kbd> or click on light bulb and then select "Rewrite Vars to Finals" or "Rewrite Finals to Vars" (use <kbd>Ctrl</kbd>+<kbd>Enter</kbd> to preview).
* rewrite option is unavailable when there are no matching variables in selected range

### Wrap With Try…Catch

wrap selected code block in a try…catch.

![20241211_WrapWithTryCatch](https://github.com/user-attachments/assets/a9620b71-6e07-4722-8ae4-d963c4798536)

* works on code selections
* to activate select a range of code and press <kbd>Ctrl</kbd>+<kbd>.</kbd> or click on light bulb and then select "Wrap With Try…Catch" (use <kbd>Ctrl</kbd>+<kbd>Enter</kbd> to preview).
* refactor option is unavailable when selected code starts and ends in two different scopes.
