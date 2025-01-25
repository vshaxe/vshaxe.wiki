Inline values are annotations added by VSCode during a debug session which will show current values of potentially relevant variables next to lines using them. 

![20250124_inline_value_debugging](https://github.com/user-attachments/assets/eb73eeec-a77f-4359-a00c-a822e1979d80)

use `"haxe.disableInlineValue": true` to disable inline value support. Note: setting `"haxe.disableRefactorCache": true` will also disable inline value feature, since it uses information from refactor cache to determine what variables to report for inline values.