To receive updates for the latest beta versions of the Mathematica plugin, you need to add the *beta repository* to your IDEA installation. After that, you will get update-notifications each time a new beta version is available which is far more frequently than updates for the stable versions.

Especially the upcoming 3.0 version will for some time only be available as a beta, as there were substantial changes to core algorithms of the plugin which need to be tested carefully. This new version will only work in IDEA 2018. Therefore, please update your IDEA installation to the latest release.

To add the beta channel in IDEA, go to *File* -> *Settings* -> *Plugins*. In this setting page, 



click on *Browse repositories...*, where you will find another button *Manage repositories*. In the dialog box that opens, press the small `+` and use the following *Repository URL*

```
https://plugins.jetbrains.com/plugins/beta/list
```

After confirming the dialog, it should look like this

![dialog](http://i.imgur.com/8DguDvY.png)

After closing this window, you can search for *Mathematica* as usual in the *Browse Repositories* window and you will find that the beta version is displayed and ready for install

![repo](http://i.imgur.com/exHPkSb.png)