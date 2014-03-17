Creating a new plugin is very simple:

1. Before you do any modding, check the file
 > C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus\Configuration.ini

 and ensure that the value for "force_delete_data_startup" is "False". If set to true the engine will delete *all* configuration and plugin settings and use the defaults every single time it is started.

2. Create a new directory for your plugin, for this example I shall use:
 > C:\Projects\MyPlugin

3. Put a file called *_Config.ini* in the plugin directory and fill it in appropriately

 ```
; Generate a new GUID at http://www.guidgenerator.com/
id=########-####-####-####-############
; Put your name here
author=John Smith
; This is a human readable category, use whatever you feel appropriate
category=content
; We'll get to what this means in a second
ignorefile=epimetheus.ignore
 ```

4. Create another file called *epimetheus.ignore*. This serves a similar purpose to ignore files in version control systems - any file which is matched by the regular expressions in this file will be completely ignored by the engine. Each line of the ignore file is a [*regular expression*](http://msdn.microsoft.com/en-us/library/az24scfc\(v=vs.110\).aspx) which is matched against the complete file path. Here's the ignore file I use as a basic template for most plugins:

 ```
.*\\.hg.*
.*\\.git.*
.*\\.svn.*
.*\\.documentation.*
 ```

 This ignores whatever flavour of version control you prefer to keep your projects in plus a directory (called *.documentation*) to keep development notes in.

5. Add an entry to Plugins.xml, this will tell the game to load your plugin when the game is run. The file is located at:
 > C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus\Data\Plugins.xml

 You should add an entry that looks like this:
 ```xml
<repository protocol="directory" enabled="true" writeable="false">
    <path><![CDATA[C:\\Projects\\MyPlugin]]></path>
</repository>
 ```

 This means the engine will copy the plugin from a directory on the local machine when it starts, see [Plugins: Plugins.xml](https://github.com/martindevans/Epimetheus-Public/wiki/Plugins:-Plugins.xml) for more detail on the syntax of this file. For distributing your plugin you will want to host it online and tell the engine to use a different method of fetching it when it loads. Read [Plugins: Distributing Plugins](https://github.com/martindevans/Epimetheus-Public/wiki/Plugins:-Distributing-Plugins) for more detail.

6. You're done! Any file you put into your plugin directory (which isn't matched by your ignore file) can be accessed by the engine. Remember that if the engine finds two files in different plugins then it cannot decide which to use and there is a conflict, which must be resolved. See [Plugins: Replacing A File In A Plugin With Your Own](https://github.com/martindevans/Epimetheus-Public/wiki/Plugins:-Replacing-a-File-In-A-Plugin-With-Your-Own) with details on how to resolve this kind of conflict.