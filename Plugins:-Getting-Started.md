In the Epimetheus Engine plugins drive everything, gameplay, behaviours, entities, content and menus are all supplied entirely from plugins. Plugins supply things to the engine in two ways:

#### 1. Scripts

Scripts are code which the engine loads into itself when the game starts. Scripts can define new entities, behaviours, gamemodes and other "programmed" elements. Scripts are _Opt In_ - To load new scripts into the engine you must build a new C# assembly using the EpimetheusPlugins assembly (which supplies base classes for various things) and then tell the engine to load your dll/exe in the config file.

#### 2. Content Files

Content is, simply, anything that the engine uses which isn't code. Textures, sound effects, shaders, 3d models and html/css/javascript files for menus. Content is _Opt Out_ - Every file in a plugin is automatically included as content unless you specifically tell the engine to ignore something in the config file.

Content is generally one of two types: Built or Unbuilt. **Built Content** is content which goes through a build stage before being put into a plugin, for example:
 - Shaders (Compiled and encoded into xnb)
 - Textures (Converted to DXT and encoded into xnb)
 - Models (Converted into engine specific model format and encoded into xnb)
 - Sound Effects (Converted into WAV and encoded into xnb)

**Unbuilt Content** is content which is included in a plugin "as is", for example:
 - Images (used in UIs)
 - HTML/CSS/Javascript (used in UIs)
 - Any raw data format used by scripts at runtime (e.g. XML/JSON)

## Loading A Plugin

Which plugins the engine loads are defined in:

 > C:\Users\\**{Username}**\AppData\Roaming\Epimetheus_Debug\data\Plugins.xml

See Plugins: [Plugins.xml](https://github.com/martindevans/Epimetheus-Public/wiki/_new?wiki[name]=Plugins%3A%20Plugins.xml) for an more information about this file.

## Structure Of A Plugin

Every plugin is loaded as a different directory within the directory:

 > C:\Users\\**{Username}**\AppData\Roaming\Epimetheus_Debug\data

The name of the directory is the name of the plugin, and thus two plugins cannot have the same name. In the root of every plugin directory is a config file called _Config.ini which configures plugin metadata. See [Plugins: _Config.ini](https://github.com/martindevans/Epimetheus-Public/wiki/Plugins:-_Config.ini) for more information about this file.

The only *required* part of a plugin is the config file, everything else is optional and depends upon what your plugin does. Some examples:

 - Building a UI plugin which includes lots of html, css and javascript files?
  - Structure it like a website with html in the root directory and separate files for css, javascript and images
 - Build a content plugin with models and shaders?
  - Split logically independent things up, e.g. have separate folders for each model with subfolders for materials.
 - Build a scripting plugin with lots of entities
  - You only have one file (your dll/exe) to worry about, so structure isn't really very important

Structure is really up to you - use whatever layout you find easiest to develop with.

Moving on:

 - Plugins: Getting Started With Scripting
 - Plugins: Getting Started With Content
 - [Plugins: Getting Started With UI](/martindevans/Epimetheus-Public/wiki/Plugins:-Getting-Started-With-UI)