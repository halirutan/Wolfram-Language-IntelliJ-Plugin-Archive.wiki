# Mathematica IntelliJIDEA Plugin Wiki

Welcome to the development Wiki of the Mathematica plugin for IDEA. Here you will find information which will help you to participate actively in the development of the plugin. 

If you just want to use the plugin you won't need all this stuff. Just download the [latest version](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/raw/master/Mathematica-IntelliJ-Plugin.jar) of the plugin and install it into your running IDEA by going to _Settings->Plugins->Install from Disk_.

If you indeed want to look at the plugin code and build the plugin yourself, you have to set up the build environment. This is explained in detail in the [Developer Documentation article](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/wiki/Join-the-development). After reading this article you should be able to build and debug the plugin and to implement you own features.

## Where to start

I suggest you start at [plugin.xml](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/blob/master/resources/META-INF/plugin.xml) and just skim through it. You'll see, that every feature is registered in this file and from there you can navigate with `Ctrl+Click` on the implementing classes. You'll see that many features are easy and require almost no logic while others (like `lang.parserDefinition`) require a lot of code if you follow all implementations.

I will publish more articles later including information about

* how easy _one line features_ are implemented (helps to understand the basic structure)
* how the lexer and parser is implemented
* how the Mathematica documentation lookup works
* how code completion works

## _Can you explain this ...?_

If you want to know a specific detail or you have a topic which should be covered just [go to this article](https://github.com/halirutan/Mathematica-IntelliJ-Plugin/wiki/Whish-List), add a headline and describe what you want.