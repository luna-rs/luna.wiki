## Introduction
This section will cover initial IDE configuration and setup for Intellij IDEA.
1. [Importing the project](#importing-the-project)
2. [Implicit predef import](#implicit-predef-import)
<br/>

## Importing the project
When importing the project into Intellij, ensure that you create it as a Maven project. The settings should look like this

![](https://i.imgur.com/1WeDJpv.png)

Once you've confirmed that, you can proceed with the default settings as normal. After you've imported the project the following folders should all have special icons

* `./plugins`
* `./src/main/java`
* `./src/main/resources/`
* `./src/test/java/`
* `./src/test/resources/`

Build the project and the excluded output folder should appear. 
<br/>
<br/>

## Implicit predef import

In `File -> Settings`, navigate to `Editor -> Code Style -> Kotlin`. Select the desired scheme ('Project' is recommended) to edit the settings for and click on `Imports`. Make it look like this

![](https://i.imgur.com/Ms0mhHk.png)

This will make it so that import api.predef.* is always imported.

***
[Continue to next section.](https://github.com/luna-rs/luna/wiki/RSA)