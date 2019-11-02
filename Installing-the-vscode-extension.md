Install the `overwatch-script-to-workshop.vsix` extension file from [releases](https://github.com/ItsDeltin/Overwatch-Script-To-Workshop/releases).

![](https://i.imgur.com/cwTBkNp.png)

In `Start Language Server.bat` make sure the `-port` argument matches the ports set in the settings `ostw.port`. Is 9145 by default. Launch the `.bat` to start the language server.

You can press `ctrl+space` to get a list of all the methods.

The extention adds a channel in vscode's output tab with the compiled workshop code. This can easily be copied into Overwatch.

![](https://i.imgur.com/bB2kZcE.png)