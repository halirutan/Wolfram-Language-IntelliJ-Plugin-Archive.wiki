#Features

This is a list of things that should work. It is not complete and very basic things are probably not mentioned because here, I will add most recent development stuff. Therefore, for explanations about basic features, please visit the [main plugin website](http://www.halirutan.de/features). Furthermore, a very short note about improvements are kept in the [Recent change notes](http://plugins.jetbrains.com/plugin/7232?pr=)

Finally, features and bugs I'm currently working on can probably best browsed by inspecting the [commit messages](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/network) and view the differences in the files.

##Feature history

---

*Completion of localized variables (Block/Module and patterns in function definitions):* IDEA will now resolve local variables you have defined, either in constructs like 


---

*Smart completion of built-in options to functions:* Beeing with the cursor at a position where inserting `Options` to built-in functions like `Plot` makes sense, you can now press `Ctrl+Shift+Space` to complete valid `Options` for that function. Example: typing `Integrate[x,x,` and pressing smart complete `Ctrl+Shift+Space` brings instantly up a list of valid options. typing `Integrate[x,x,GC` and doing the same generates `Integrate[x,x,GenerateConditions -> `