## Introduction
This section will explain what plugins are and how they're structured.
1. [What is a plugin?](#what-is-a-plugin)
2. [Script dependency (.kt)](#script-dependency-kt)
3. [Script (.kts)](#script-kts)
4. [Metadata (.toml)](#metadata-toml)
<br/>

## What is a plugin?
A plugin is a group of files contained within a single folder that make up a specific piece of content. Plugins are designed to be toggled on and off within the plugin GUI whenever desired; for instance, turning on a "Double XP" plugin during a double xp weekend (and turning it off once the weekend ends).

Plugins are made up of a few different files
* Script dependencies (.kt files)
* Scripts (.kts files)
* Metadata (.toml file)
<br/>

## Script dependency (.kt)
A script dependency is a _compiled_ .kt file that one or more scripts depend on. Script dependencies can interact with any other compiled Kotlin or Java files in the codebase. Although Java classes **can** retrieve values and functions from script dependencies, they shouldn't because its indicative of bad design. Script dependency class names follow Java class naming conventions.
<br/>
<br/>

## Script (.kts)
A script is an _interpreted_ .kts file that nothing depends on. It can access all script dependencies and Java files in the codebase. Every script file must have `import api.predef.*` as the topmost declaration in order to have all scripting functionality within local scope.

Scripts **can** have class declarations, but they will only be visible to members in the file they're declared in. The file names follow _camelCase_ naming conventions.

Warning: Scripts **cannot** declare top level values with `private` or interpretation will fail when the value is accessed. To minimize potential errors, **nothing** should be declared with `private` inside scripts.

Also please note that only code within listeners is executed on the game thread. For that reason, all initialization logic should be within a `ServerLaunchEvent`.

```kotlin
import api.predef.*

// Do this!
on(ServerLaunchEvent::class) {
    world.addNpc(id = 1, x = 3200, y = 3200)
}

// Don't do this...
world.addNpc(id = 1, x = 3200, y = 3200)
```
<br/>

## Metadata (.toml)
Metadata is a parsed .toml file simply named "plugin." It contains a few placeholders for entering data about the plugin
* _Name_: The name of the plugin 
* _Description_: What does the plugin do?
* _Version_: The version of Luna this plugin is compatible with
* _Authors_: Who wrote this plugin?

All plugins **must** have a metadata file or they won't be parsed.
***
[Continue to next section.](https://github.com/luna-rs/luna/wiki/Plugin-API)