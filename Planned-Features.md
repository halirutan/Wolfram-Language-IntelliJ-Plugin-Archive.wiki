You may have seen the list of currently unimplemented features in the [README.md](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/master/README.md). Let's create here some more detailed information about what the features will do and how those are implemented through the IDEA API

## Sophisticated code highlighting features

The basic highlighting which is currently implemented is purely done through the lexical scanning. With this we can recognize what a identifier, operator, numbers, strings and comments are but that's almost it. With a full parse tree we are able to much more than that. Let me explain this a bit more and consider for this the following short code

    Block[{x=3},
      x+y
    ]
The plugin parses this snip and creates a parse tree.
You can always inspect the parse tree inside IDEA by installing the *Psi Viewer* plugin and make a right click during edition *Mathematica* code and chose *Psi Viewer -> View entire file*.

![Parse tree](img/parse.png)

too late... will continue soon.
