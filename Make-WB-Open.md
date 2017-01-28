#Request to put Wolfram Workbench Eclipse plugin sources on GitHub

In 2016, Wolfram took a big step from the user's perspective and made the [Wolfram Workbench][1] freely available. Until then, the IDE for creating full-fledged Mathematica packages was only available to Premier users. Making the primary development tool freely available was one of Wolfram's great decisions because it helps to spread the language, making it more widely applicable, and it supports the people who write packages.

Keeping the primary development tool private was an awful decision in the first place if Wolfram's goal is to spread the programming language, make it wider applicable and support developers to write packages.

With Workbench freely available, why would it be vastly beneficial to have access to its sources? Because it is a great resource for developers to learn how to use advanced technologies like `JLink`, to see how it can be used to interact with Mathematica. One recent similar example was the publication of [GitLink][2] generously donated by John Fultz. Inspecting his code gave us so many ideas, especially how to extend the argument completion for Mathematica.

In the case of Workbench, there is so much more we can learn from

* it shows how documentation can be built and deployed
* it shows how one can control the Mathematica front end over `JLink`
* it contains a parser for the Wolfram Language
* it has an implementation that shows how debugging code works

These four points are only the first one that came to my head. I'm sure there is a lot more to it. 

Besides using the code as a resource for learning, there is an additional point: People would be able to track down bugs by themselves. Even if we have only a few developers who use WL and are fluent in Java, the chances are good that they start a debugger and track down an issue when something went wrong. In a best case scenario, Wolfram gets high-quality patches for free.

All that being said, I would be delighted if Wolfram would consider making the Workbench Eclipse plugin code public

[1]: https://www.wolfram.com/workbench
[2]: https://github.com/WolframResearch/GitLink