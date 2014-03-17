When the game looks for content it searches for a match to the query in every single installed plugin for a file (which isn't ignored) which matches the query. For example the main menu will load a file called "MainMenu.html". When *two* files match a query there is a conflict (and the game returns a 404 status plus a response body with a list of matched files). To replace a file in a plugin with a file from your own plugin you must resolve this conflict by properly configuring plugins.

There are two ways to achieve this.

### Delete The Plugin

This is the nuclear option - if you are replacing an entire plugin with another then you simply don't need the old one installed any more. Simply remove the \<plugin\> entry from [Plugins.xml](https://github.com/martindevans/Epimetheus-Public/wiki/Plugins:-Plugins.xml) for the plugin which is being replaced. The engine will no longer load this plugin and there will be no conflicts.

If you're only replacing *part* of a plugin and still need to use bits from the old plugin (e.g. installing custom CSS styles for the MainMenu) then this is no use.

### Ignore The Offending File

In [Plugins.xml](https://github.com/martindevans/Epimetheus-Public/wiki/Plugins:-Plugins.xml) you can configure things for the engine to do after it has updated a plugin. One thing that can be done is to add additional entries to the ignore regex for the plugin. For the purposes of demonstration, let's assume you're replacing MainMenu.html from the default MainMenu plugin with your own MainMenu.html, you would change this entry in Plugins.xml:

```xml
<!-- This is the entry for the default Main Menu plugin -->
<repository protocol="directory" enabled="true" writeable="false">
  <path><![CDATA[DefaultPlugins\MainMenu]]></path>
</repository>
```

To include a new element:

```xml
<!-- This is still the entry for the default Main Menu plugin -->
<repository protocol="directory" enabled="true" writeable="false">
  <path><![CDATA[DefaultPlugins\MainMenu]]></path>
  <PostPull>
    <Glob action="ignore"><![CDATA[.*MainMenu\.html]]></Glob>
  </PostPull>
</repository>
```

Now when the engine looks for MainMenu.html the match from the *DefaultPlugins\MainMenu* plugin will be ignored because it matches the specified regular expression. In this way you are essentially uninstalling individual *parts* of the plugin which you want to replace, but keeping all the parts you want.