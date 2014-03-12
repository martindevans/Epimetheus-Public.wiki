This guide will walk you through how to replace a content file from one plugin with a file from another plugin. Specifically replacing the MainMenu.

### Before You Start Any Modding

Plugins are fetched by the game when it starts up, which plugins it fetches are defined in DataRepositories.xml (C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus_Debug\Data\DataRepositories.xml) - if this doesn't exist the game creates a default one for you. By default the game deletes everything in the data directory and installs a clean copy _every single time the game is started_. Since you're modding things you don't want the game to do this! In Configuration.ini (C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus_Debug\Configuration.ini) change:

 > force_delete_data_startup=True

to:

 > force_delete_data_startup=False

After changing the setting run the game to make sure that it worked (I'm pretty sure this works). Also, when starting the game don't have any files or folders which are descendents of C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus_Debug\Data open - the game will fail to delete the file/folder (because it's in use) and crash.

### Replacing The Main Menu

The main menu is loaded from "MainMenu.html". This means _any_ file named MainMenu.html in _any_ plugin is a candidate for the main menu. If there are 2 or more candidates the engine cannot choose which one to use **and fails** (404). This means you need to remove the default main menu to replace it with your own. There are three ways to do this (1 and 2 are temporary, track progress in [issue#90](https://github.com/martindevans/Heist/issues/90)):

#### Ignore the file
In the UI plugin \_Config.ini (C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus_Debug\Data\UI\\\_Config.ini) add a line:

 > ignore=.*\\MainMenu\.html

This means all files which match this regex in this plugin are not used, now you can put your own MainMenu.html in your own plugin

#### Delete the file
In DataRepositories.xml (C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus_Debug\Data\DataRepositories.xml) there is an entry like this:

```xml
<repository protocol="directory" enabled="true" writeable="false">
  <path><![CDATA[DefaultPlugins\MainMenu]]></path>
</repository>
```

Update it to look like this:

```xml
<repository protocol="directory" enabled="true" writeable="false">
  <path><![CDATA[DefaultPlugins\MainMenu]]></path>
  <PostPull>
    <Glob action="delete"><![CDATA[*.\\MainMenu\.html]]></Glob>
  </PostPull>
</repository>
```

This means that after the repository is updated all files and folders (in this repo) which match this regex will be deleted.

#### Delete The Entire Plugin

This is the nuclear option, just remove the plugin from the game.

```xml
<repository protocol="directory" enabled="true" writeable="false">
  <path><![CDATA[DefaultPlugins\MainMenu]]></path>
</repository>
```

Remove that altogether and there's no longer a MainMenu.

### Which shall I use?

Option 1 can't really be used for overriding - as soon as the plugin updates your change to the config will be lost (or more likely there will be a merge conflict). Therefore use option 1 or 2 for overriding/replacing things. Use option 2 (PostPull delete of the single file) if you need some bits of the MainMenu plugin to use in your own menu. Use option 3 if you're planning to replace the entire main menu plugin and it's all useless to you.

Option 1 is handy to know about though - if you have your plugin in version control it's useful to add a line ignoring the version control folders:

    ignore=(.*\.hg.*)|(.*\.git.*)|(.*\.svn.*)

This way, the engine won't get confused by finding 2 copies of every file (the real one, and it's history in the version control).

## Building A New MainMenu

The current convention (feel free to ignore this convention if you have a better idea) is to do everything with [RequireJS](http://requirejs.org/). With RequireJS you just have one single script tag at the top of your page and this starts things asynchronously loading (recursively loading dependencies as they are needed). This is taken to the extreme in the current HUDs for both gamemodes - both use UiTemplate.html which looks like this:

```html
<html>
    <head>
        <title>UI Template</title>
        <script type="text/javascript" data-main="@Model.mainjs" src="http://localhost:41338/modifications/repositories/22b3ac4b-54d4-4265-9ac4-9b755a0eb515/content/Javascript/require/require.js"></script>
        <style>/* Style reset omitted here */</style>
    </head>
    <body>
    </body>
</html>
```

As you can see this is a completely blank page with just a requirejs script (loaded from a magic path, more on that later) The main.js script path is injected from @Model.mainjs (more on that later too) and everything is generated from the JS. This is awesome for HUDs because it means you can just inject some new plugins and they get put into the page without having to modify the markup (see more in depth thought on this system [here](http://martindevans.me/heist/2014/03/09/Changelog-3/)).

##### Magic Paths?

The engine has a path which loads a specific file from a specific plugin:

 > http://localhost:41338/modifications/repositories/**{plugin ID}**/content/**{Path from root of plugin}**

The magic path in the example above is to requirejs in the default UI plugin (which has GUID *22b3ac4b-54d4-4265-9ac4-9b755a0eb515*). This is a plugin which will always be present because it will only contain really important core UI stuff (this promise is currently violated because MainMenu.html and Lobby.html are in here, but they won't be in the future).

##### Magic Models?

When the engine renders a html file it doesn't just print it verbatim from file it renders it as a [Super Simple View Engine](https://github.com/NancyFx/Nancy/wiki/The-Super-Simple-View-Engine) template. For the purposes of the MainMenu and the lobby you can safely ignore this feature - the model is empty for both these views and so there's nothing useful here!

For the recklessly curious, you can render a view by using the same content path as above, but with some extra options in the query string. To locate your content, as before:

 > http://localhost:41338/modifications/repositories/**{plugin ID}**/content/**{Path from root of plugin}**

Using a query string to inject a model:

 > ?asView=true&foo=bar&bash=2

"asView=true" Will (attempt to) render the file, only files with extensions **sshtml, html or htm** will render as views with other parameters injected as the model. In this example @Model.foo will be "bar" and @Model.bash will be "2".

## Back On Topic, Building A New MainMenu

1. Create a file called MainMenu.html
2. Pull in RequireJS using *http://localhost:41338/modifications/repositories/22b3ac4b-54d4-4265-9ac4-9b755a0eb515/content/Javascript/require/require.js*
3. Set the data-main attribute to point to a main.js file, the path is relative to your MainMenu.html
4. In main.js write a RequireJS entry point which loads up stuff you need. The current main menu is a horribly written mess which needs rewriting, but at least it can serve as an example, it's main.js is located at [http://localhost:41338/modifications/repositories/22b3ac4b-54d4-4265-9ac4-9b755a0eb515/content/Screens/MainMenu2/js/main.js](http://localhost:41338/modifications/repositories/22b3ac4b-54d4-4265-9ac4-9b755a0eb515/content/Screens/MainMenu2/js/main.js) and can serve as an example of what should be going on here.
5. Write some module which your main.js can require. This is pretty simple:

```javascript
define(["jquery", "domReady!"], function ($, document) {  //requires are put into these variables in order.
    //Everything defined in this scope is effectively private
    function PrivateHelper(element) {
        element.remove();
    }

    //Everything defined as a member of module will be public
    var module = {
        llamas: 1,  //Public variable

        ExtremelyHelpfulFunction: function() { //Public function
            PrivateHelper($(document.body));   //Calling private helpers
        }
    };

    return module;
});
```

### Useful stuff you can do with RequireJS

Look at the bottom of [RequireJS](http://localhost:41338/modifications/repositories/22b3ac4b-54d4-4265-9ac4-9b755a0eb515/content/Javascript/require/require.js) to see the things you can require

 - Require things in relative paths by simply requiring "../directory/file.ext"
 - Require a load of useful stuff:
   - "domReady!" delays function until dom is ready. Returns the document object.
   - "css" returns a function which you can call to inject a css file into the page
   - "text!Some/Path" returns the path loaded from the given path (e.g. a html or css file)
   - "jquery" is obvious
   - "jquery.isotope" is [isotope](http://isotope.metafizzy.co/)
   - "jquery.any" is a tiny helper method I used as a test case for jquery plguins
   - "jquery.loading" injects the spinning ball loader used on the menus
   - "d3" is [d3js](http://d3js.org/)
   - "moment" is [momentjs](http://momentjs.com/)
   - "humanize" is [humanize](https://github.com/taijinlee/humanize)
   - "epimetheus-*" are various useful helpers for interacting with the game API
     - "epimetheus-base" has very basic API functions (e.g. module.IsInGame() and module.Exit())
     - "epimetheus-configuration" has methods for getting and setting config values
     - "epimetheus-Lobby" creating, joining, finding, interacting with lobbies
     - "epimetheus-Messaging" sending and receiving websocket messages to the game engine (generally used in game plugins for live messages.
     - "epimetheus-Repositories" listing, adding, removing and disabling installed plugins
     - "epimetheus-scene" interacting with the scene graph when a game is running (be careful with this one, you can really easily annihilate performance). It's generally only needed for debugging stuff.
     - "epimetheus-screens" transitioning screens (main menu, lobby, gameplay, loading etc)
     - "epimetheus-scripts" getting available scripts from plugins
   - "content-search/Some/Path.ext" searches installed plugins for a file which is at this path. Using this rather than a relative path allows your plugin to in turn have parts of itself replaced with plugins.

### Help! This Is Very Confusing

Yes, I agree.

There are two types of confusing:
 1. It's badly documented. This sucks, but it'll get better. If you suggest an area you particularly want docs on I can focus that.
 2. It's a horrible interface, designed by a blind Llama. Well, that's unfortunate. Tell me what you dislike because I'm open to changing things if they're really that bad.

In either case, you can contact me for help at:
 - [Steam](http://steamcommunity.com/id/Martindevans)
 - Email (martin@placeholder-software.co.uk)
 - [Open an issue](https://github.com/martindevans/Epimetheus-Public/issues) for longer/public discussion of problems