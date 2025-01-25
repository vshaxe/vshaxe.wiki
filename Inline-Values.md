Inline values are annotations added by VSCode during a debug session which will show current values of potentially relevant variables next to lines using them. 



use `"haxe.disableInlineValue": true` to disable inline value support. Note: setting `"haxe.disableRefactorCache": true` will also disable inline value feature, since it uses information from refactor cache to determine what variables to report for inline values.