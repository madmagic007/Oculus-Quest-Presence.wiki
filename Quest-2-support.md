# Quest 2 support
Because of an issue in the Quest 2's os, the one permission that is needed for this tool to work, could not be granted in the app itself. Therefore an ADB command has to be ran. Follow these steps:

* Connect the Quest 2 to your computer and open sidequest. Makse sure the Quest 2 is detected by sidequest.
* Click the "Run ADB commands" button at the top right and click on "CUSTOM COMMAND".
* Enter ``adb shell "package=com.madmagic.oqrpc; op=PACKAGE_USAGE_STATS; appops set $package $op allow --user `dumpsys package $package | grep userId= | grep -Eo '[0-9]+'`"`` and click Run command.
* If everything was succesfull, it should say "Command completed" and when opening the oqrpc app on the Quest 2, the window dialog shouldn't appear and the tool will function fine.

