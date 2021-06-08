# Quest 2 support

In the past, the Quest 2 would have an issue causing the app to crash when trying to grant the permission. A workaround would be using the adb comand listed below. A recent update fixed the crashing so now the permission can be granted thesame way on the Qoest 1 and 2. If any crashing or other issues related to the permission granting persist, clsoe the app and run the below command (The command works on both the Quest 1 and 2). After succesfull execution, restart the application and follow normal setup. Do not click the request permission button as it would have the issues again.

---

## For some reason this command doesn't work on Mac. You have to use a windows machine to run it. More info and if you are unable to connect quest to a windows pc, read <a href="https://github.com/madmagic007/Oculus-Quest-Presence/issues/26">this</a>
Because of a past issue in the Quest 2's os, the one permission that is needed for this tool to work, could not be granted in the app itself. Therefore an ADB command has to be ran. Follow these steps:

* Connect the Quest 2 to your computer and open sidequest. Make sure the Quest 2 is detected by sidequest and that the apk is already installed.
* Click the "Run ADB commands" button at the top right and click on "CUSTOM COMMAND".
* Enter ``adb shell "package=com.madmagic.oqrpc; op=GET_USAGE_STATS; appops set $package $op allow --user `dumpsys package $package | grep userId= | grep -Eo '[0-9]+'`"`` and click Run command.
* If everything was succesfull, it should say "Command completed".

