Overwatch Script To Workshop supports decompiling workshop code into OSTW code.

You can decompile using the `Overwatch Script To Workshop: Decompile clipboard to file` command or the `ostw.decompile.insert` hotkey, which is `ctrl+k` then `ctrl+v` by default.

## Decompiling entire gamemodes

Import or load the preset of the gamemode you want to decompile. Then click the `Copy Settings` button in the Settings menu.

!['Copy Settings' button](https://i.imgur.com/QE0q7DP.png)

With the workshop code in your clipboard, run the `Overwatch Script To Workshop: Decompile workshop code from clipboard to file` command.

![Decompile command](https://i.imgur.com/3tLJVh1.png)

This will reveal a save prompt that will save the create OSTW file.

![Save script file](https://i.imgur.com/HuEg9E3.png)

If the gamemode modified any lobby settings, a settings file will be created along with the script file.

## Decompiling just rules, actions, or conditions

Using the `ostw.decompile.insert` hotkey, you can decompile just certain parts of a gamemode.

### Rules

![Rule copy](https://i.imgur.com/LJph9vE.png)
![Rule copy result](https://i.imgur.com/4kfucLL.png)

### Conditions

![Condition copy](https://i.imgur.com/T78vEhK.png)
![Condition copy result](https://i.imgur.com/rEa4Tmb.png)

### Actions

![Action copy](https://i.imgur.com/FOoXHoh.png)
![Action copy result](https://i.imgur.com/dH7FVHY.png)

### Current variable set as actions

![Action set copy](https://i.imgur.com/hvym12a.png)
![Action set copy result](https://i.imgur.com/hN3YjBS.png)