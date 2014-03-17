So you want to write a new UI for Epimetheus, either a menu screen or an in game HUD. UIs in Epimetheus are all web pages, in the case of a HUD it has a transparent background and is painted on top of the game world. Epimetheus runs a locally hosted web server which makes building UIs very similar to building any other web page.

1. Follow the instructions [here](https://github.com/martindevans/Epimetheus-Public/wiki/Plugins:-Creating-A-New-Plugin) for creating a new blank plugin.
2. Create your UI using normal web technology. If you want to test some changes simply restart the game (to reload the content) and load your page up in a browser by navigating to:

 > http://localhost:41338/modifications/repositories/content/**your plugin guid**/**path from root of plugin to page**

 e.g. The default main menu (assuming it is installed) can be found at:

 > http://localhost:41338/modifications/repositories/content/2EACC7FB-C75F-4D18-8B70-6F44FCCEB297/MainMenu.html

 To load content on your page you can use relative URLs, e.g.

 > &lt;img src="relative/path/to/image/in/plugin.png" /&gt;

 Or search *all* plugins for content which matches a search path, for example:

 > &lt;img src="http://localhost:41338/modification/content/search/path/to/image.png" /&gt;

3. Assuming you have replaced an existing UI (e.g. MainMenu.html) you need to resolve the conflict between the default *MainMenu.html* and your *MainMenu.html*. See [here](https://github.com/martindevans/Epimetheus-Public/wiki/Plugins:-Replacing-a-File-In-A-Plugin-With-Your-Own) for instructions on how to do this.

