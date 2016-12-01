[Code Inspections inside IDEA](https://www.jetbrains.com/help/idea/2016.3/code-inspection.html) are used to highlight probable errors by analyzing the structure and content of your code. They run in the background automatically and issue warnings that help you to write correct *Mathematica* code. Each inspection has a definite purpose and can be adjusted or turned off easily. You can find the settings for all *Mathematica* inspections by navigating to

* *File → Settings → Editor → Inspections → Mathematica*

# Language version inspection

If you develop *Mathematica* code, you might not have the latest version available or, which is more likely, you try to keep some backward compatibility with former versions of *Mathematica*. The *language version inspections* will help you by flagging functions and constructs that are not yet available in the *Mathematica* version you are developing for. 

Below, you see a screenshot of a file that contains an `Association` and functions that are not available in *Mathematica* version 9. The inspection will mark them as errors and give you helpful insight in which version the feature was introduced to *Mathematica*

[[[img/insp_ass1.png]]](img/insp_ass1.png)

There are two ways to select the version you are developing for and both can be set in the settings page

- You can use the version of your *Mathematica* installation that you can set by creating a new or selecting a *Mathematica SDK* under *File  → Project Structure → Project → Project SDK*. In this case, select checkbox *Use Project SDK Language Level* as shown in the image below.
- You can ignore your Project SDK and set a *Mathematica* version explicitly by unchecking *Use Project SDK* and by selecting a version.

[[[img/insp_ass2.png]]](img/insp_ass2.png)

# Missing comma or semicolon

Missing commas can lead to very surprising behavior because *Mathematica* treats expressions that are separated by whitespace as multiplication. In long expressions that are broken into several lines, this can be a hard to spot an error. Consider the following code

```mathematica
Join[
 {1, 2, 3, 4, 5, 6, 7}
 {1, 2, 3, 4, 5, 6, 7}
 ]
```

This is completely correct code but it leads to the result `{1, 4, 9, 16, 25, 36, 49}` which is clearly not intended here. The reason is that the line break with the missing comma is interpreted as multiplication of the two lists. Now consider that for instance in a `Module` with a very long list of variables this leads to hard to find bugs. IDEA will help you out by annotating such places

[[img/insp_comma.png]]

The same issue can happen with missing semicolons resulting in unwanted multiplication of expressions. IDEA will warn you about those issues as well. Note that the small indicators on the right side where the scrollbar is point to places where errors and possible bugs were found

[[img/insp_semicolon.png]]

Finally, in package code some user prefer to make a semicolon after each definition others don't. Most of the users although will mix both styles together. IDEA has a separate inspection that indicates missing semicolons at file scope that helps you to put semicolons consistently if you prefer that.