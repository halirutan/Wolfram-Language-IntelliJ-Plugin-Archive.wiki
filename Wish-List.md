# Please insert your ideas

## Make language injections work in strings

[Language injections](http://www.jetbrains.com/idea/webhelp/using-language-injections.html) make it easier to edit code written in a different language when it's embedded in a string or a comment.  Currently the feature works in comments, but not in strings.

## Highlighting of localized variables

If you could make a distinction between the different types of local variables, that would be nice. For instance, I consider pattern local variables (`f[x_] := x`), Module/Block local variables (`Module[{x},...]`) and iterator local variables (`Table[..., {x...}]`) to be different and highlight them differently in my FE. The Workbench at present doesn't distinguish the three, but since you have all the info, it might be nice to do it

## Extend the number of categories available for separate highlighting.

1. `Slot` and `SlotSequence`, including their numbered forms, e.g. `#4` or `##6`.
2. `List` braces, Function braces, and `Part` should be separate from each other.
3. Patterns separate from operators.
  Ideally, this we should be able to separate Blank (`_`), and siblings, from `PatternTest`, but this may already be covered by separating them from Operators.
4. Mathematica markup, e.g. `\[Alpha]`, etc.

## Highlighting locally defined functions

It would be nice if a distinction could be made between ``System` `` symbols and locally defined symbols. Note, this differs somewhat from highlighting localized variables as scope is not needed. As an additional possibility, symbols from packages could be highlighted differently from both system symbols and local symbols. Ideally, this should include all packages, but limiting to packages withing the project would be sufficient.

## Edit me!
Edit me!