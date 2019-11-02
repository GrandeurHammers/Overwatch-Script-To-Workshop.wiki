## Getting started

### Exporting your script to Overwatch

If you are not using the vscode extension, drop your OSTW script into Deltinteger.exe. The script will be translated to workshop code which will be copied into your clipboard. 

If you are using the vscode extension, it adds a channel in vscode's output tab with the compiled workshop code. This can easily be copied into Overwatch. Press `ctrl + shift + u` and open the `Workshop Code` tab. Click on the output window, press `ctrl + a` and copy the output to your clipboard.

![](https://i.imgur.com/bB2kZcE.png)

If you already copied code into the workshop, click `Select All` then delete the rules. Open the variables menu and click `Reset To Defaults`.
![](https://i.imgur.com/92fUQKG.png)
![](https://i.imgur.com/G5KKAHf.png)

After it is copied, click the `Paste Rule` button in Overwatch.

![](https://i.imgur.com/Fd3HvK6.png)

### Installing the vscode extension

Install the `overwatch-script-to-workshop.vsix` extension file from [releases](https://github.com/ItsDeltin/Overwatch-Script-To-Workshop/releases).

![](https://i.imgur.com/cwTBkNp.png)

In `Start Language Server.bat` make sure the `-port` argument matches the ports set in the settings `ostw.port`. Is 9145 by default. Launch the `.bat` to start the language server.

You can press `ctrl+space` to get a list of all the methods.