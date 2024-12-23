"Rename Symbol" (<kbd>F2</kbd>) allows you to rename variables, fields, function parameters, types or packages. It's smart enough to deal with shadowing or conflicts with existing field names:

![](images/rename-symbol/rename-conflict.gif)

"Rename symbol" uses [rename](https://github.com/HaxeCheckstyle/haxe-rename) lib to provide all rename and file move information.

Rename Symbol as well as new [refactoring options](https://github.com/vshaxe/vshaxe/wiki/Code-Refactoring) use new refactor cache which auto-detects your classpaths and updates identifier info while you work on your code. 
for Haxe versions that don't support `haxe.display.ServerMethods.Contexts` you will still have to configure your classpath manually via `haxe.renameSourceFolders` config option (defaults to `["src, "source", "Source", "test", "tests"]`).

you can disable refactor cache by setting `haxe.disableRefactorCache` to `true` (NOTE: this will also disable all rename and refactoring options).

make sure you preview any changes by pressing <kbd>Ctrl</kbd>+<kbd>Enter</kbd> before applying them.