If you are interested in compiling the plugin for yourself and probably implement features or fix bugs, then the first thing you need is to set up the development environment. I created two screen-casts for this purpose where the first explains how to download and install Java and IDEA and the second shows how to set up IDEA properly. 

* [Part 1](http://youtu.be/F7XlwZEo7TI) 
* [Part 2](http://youtu.be/gVsQCl56Rjs)

When you don't like to watch video, below is a detailed step by step list:

* Download and install [a Java Development Kit version 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* Download and install the [Community Edition of IntelliJIDEA](http://www.jetbrains.com/idea/download/index.html) and download the sources of IDEA either as [tar package](http://www.jetbrains.org/display/IJOS/Download) or check it out from the [GitHub repository](https://github.com/JetBrains/intellij-community). When you checked it out from the repository, you might want to find your IntelliJIDEA application version and then bring your sources to a close version with e.g. `git checkout idea/129.354`. To find all possible tags, you could use something along `git tag | grep idea/129.`
* In Linux you might have to set `IDEA_JDK` to the extracted JDK in the file `bin/idea.sh` in the folder of the Community Edition.
* When IDEA is running then go to _Settings -> Plugins_ and install the `Plugin DevKit`, `Groovy` and `UI Designer` plugins. Restart IDEA.
* Check out the sources of the _Mathematica IntelliJIDEA Plugin_ by using (in menu VCS) _Check out from Version Control_. As as source you give https://github.com/halirutan/Mathematica-IntelliJ-Plugin.git
* Click through the wizard to create a new project from that. Deselect the use of `Mathematica-IntelliJ-Plugin.jar` as library and re-use the IDEA Module file which comes from the repository. Ignore the SDK warning for now.
* When the project is open, you need to define the SDK which is used for compiling the stuff. Go to _Project Structure -> SDKs_ and add (+) a new JDK which points to the downloaded Java. If you have downloaded the JDK API doc as well as zip-file, then click on the _Documentation Paths_ tab and attach it.
* In _SDKs_ click add again and select _IntelliJ Platform Plugin SDK_. As location you choose the install-path of the **IDEA application you are running**! Go then to the tab _Sourcepath_ and click add an find the location of the IDEA sources you have downloaded.
* Finally, go to _Project_ on the left side and assign this IntelliJ SDK as _Project SDK_. Close the _Project Structure_ settings and build the project.
* To Run/Debug the plugin you need to create a _Run Configuration_. Go to _Run -> Edit Configurations_ and add a new _Plugin_ configuration. Name it and and ensure that the _Use classpath of module_ points to _Mathematica-IntelliJ-Plugin_.
* Now you can Debug (`Shift+F9`) or Run (`Shift+F10`) the plugin.
* If you do this the first time, then it a new _Sandbox IDEA_ is started which ask you whether you want to import settings and stuff. In OSX this window is sometimes covered, so watch out. When you sandbox IDEA is started, you should be able to create a new project and select _Mathematica Module_. In the context menu for _New File_ there should now be a button for Mathematica files.
* If something goes wrong, please check **in the sandbox IDEA** whether the _Mathematica Language Plugin_ is selected under _Settings->Plugins_.