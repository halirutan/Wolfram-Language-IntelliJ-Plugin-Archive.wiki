This is a list of things that should work. The list is not complete and will contain only the most recent development stuff. Therefore, for explanations about basic features, please visit the [main plugin website](http://www.halirutan.de/features). Furthermore, a very short note about improvements are kept in the [Recent change notes](http://plugins.jetbrains.com/plugin/7232?pr=)

Finally, features and bugs I'm currently working on can probably best browsed by inspecting the [commit messages](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/network) and view the differences in the files.

##New Features and Bugfixes

---
#### May 25th 2014 (version 0.2.4)
- Major improvements for the correct highlighting and updating of highlighting during code edits
- Sometimes after a new plugin-version was pushed, the plugin marked files with errors all over the place, although they were correct. This should not happen anymore.


---

*Completion and highlighting of localized variables (Block/Module and patterns in function definitions and rules):* IDEA will now resolve local variables you have defined in several constructs:

- Patterns when you define functions/variables like `f[x_]:=x^2`
- Patterns in `expr /. {a_} :> a`
- `Module`, `Block`, `With`, `DynamicModule`
- `Function[arg,..]` or `Function[{a1,a2},..]` (`Function[#1+#2]` no implemented yet)
- `Table`, `Sum`, `Integrate`, `NSum`, `Plot`, `Plot3D`, `ContourPlot`, `ContourPlot3D`
- `Manipulate`
- `Limit[expr, x->x0]`

Note that now even more complicated things like

    (head:f)[yy:Verbatim[xx_]] := {head,yy}

are recognized.

----

*Smart completion for `Message`*: Pressing `Ctrl+Shift+Space` when you are inside `Message[]` will scan the whole file for defined messages suggest them.

---

*Smart completion of built-in options to functions:* Beeing with the cursor at a position where inserting `Options` to built-in functions like `Plot` makes sense, you can now press `Ctrl+Shift+Space` to complete valid `Options` for that function. Example: typing `Integrate[x,x,` and pressing smart complete `Ctrl+Shift+Space` brings instantly up a list of valid options. typing `Integrate[x,x,GC` and doing the same generates `Integrate[x,x,GenerateConditions -> `