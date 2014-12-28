Plugins.xml is a file which tells the engine what plugins to load and where to load them from. It is located at:

 > C:\Users\\**{Username}**\AppData\Roaming\Epimetheus_Debug\Data\Plugins.xml

To install a new mod you just have to place an entry into this file, when the game starts it will parse the file and load every plugin. The XML to load a plugin looks like this:

```
<plugins>
  <plugin protocol="{How To Load The Plugin}" enabled="True | False" writeable="True | False">
    <path>{Where To Get The Plugin From}</path>
  </plugin>
</plugins>
```

### Protocol (attribute)

This tells the engine *how* to load the plugin, there are four options:

##### Directory
Copy from another directory on the same computer. This is very useful for plugin development (copy the build directory of your plugin).

##### Http-Zip
Download a zip file from a URL and unzip it. This is the normal way to distribute plugins.

##### Bitbucket
Pull the given bitbucket project, or if Mercurial is not installed on the PC use Http-Zip to download the project.

##### Hg
Mercurial pull the project from a URL. Requires Mercurial installed on the PC.

### Enabled (attribute)

This simply tells the engine if the plugin is enabled. If this is set to False then the plugin is still listed in menus, but it is not loaded and will have no effect on the game.

### Writeable (attribute)

Indicates if this directory is writeable by the engine. For most plugins this should be false.

### Path (element)

The path to get the plugin from. due to the nature of paths and URLs it's often useful to put CDATA in this section, For example:

```
<path><![CDATA[C:\Users\Username\Documents\PluginsDevelopment\deathmatch-gamemode\bin\x86\Release]]></path>
```

## PostPull (element)

This is an optional element with a list of things to do after the engine has completed "pulling" (i.e. getting a plugin from wherever specified). It has two kinds of child elements, *Metadata* and *Regex*.

### Metadata (element)

This allows you to change metadata associated with a plugin. The initial metadata associated with a plugin is all the data in [_Config.ini](https://github.com/martindevans/Epimetheus-Public/wiki/Plugins:-_Config.ini) and is set by the plugin author. A metadata element looks like this:

```
<Metadata action="{What To Do}" key="{Key To Do It To}">{Value}</Metadata>
```

The three possible actions are:
 - *Set*, Set the key to the given value
 - *Add*, Add a new key, and set it to the given value. If the key already exists does nothing.
 - *Delete*, Delete the given key.

### Regex

This allows you to match files in the plugin using a [regular expression](http://msdn.microsoft.com/en-us/library/az24scfc.aspx) and then take actions on the files matched. A Regex element looks like (the CDATA is not strictly necessary here, but putting XML escaping inside an regular expression is just horrible):

```
<Regex action="{What To Do}"><![CDATA[{Regular Expression}]]></Regex>
```

There are two possible actions:
 - *Delete*, delete all matched files and directories
 - *Ignore*, ignores all matched files and directories

## Example

Here is an example Plugins.xml taken from my computer:

```
<plugins>
  <!-- User interface -->
  <plugin protocol="directory" enabled="True" writeable="False">
    <path><![CDATA[UI]]></path>
  </plugin>
  <plugin protocol="directory" enabled="True" writeable="False">
    <path><![CDATA[DefaultPlugins\Lobby]]></path>
  </plugin>
  <plugin protocol="directory" enabled="True" writeable="False">
    <path><![CDATA[DefaultPlugins\MainMenu]]></path>
  </plugin>
  <plugin protocol="directory" enabled="True" writeable="False">
    <path><![CDATA[\\MARTIN-PC\Users\Martin\Documents\Heist2\Base-GameUI]]></path>
    <PostPull>
      <Regex action="delete"><![CDATA[.*\\.hg.*]]></Regex>
      <Regex action="delete"><![CDATA[.*\\.git.*]]></Regex>
    </PostPull>
  </plugin>
  
  <!-- Gamemodes -->
  <!--<plugin protocol="directory" enabled="True" writeable="False" name="construct-gamemode">
    <path><![CDATA[\\MARTIN-PC\Users\Martin\Documents\Heist2\construct-gamemode\Construct Gamemode\bin\Release]]></path>
  </plugin>-->
  <plugin protocol="directory" enabled="True" writeable="False" name="deathmatch-gamemode">
    <path><![CDATA[\\MARTIN-PC\Users\Martin\Documents\Heist2\deathmatch-gamemode\Deathmatch Gamemode\bin\x86\Release]]></path>
  </plugin>
  <!--<plugin protocol="directory" enabled="True" writeable="False" name="heist-gamemode">
    <path><![CDATA[\\MARTIN-PC\Users\Martin\Documents\Heist2\heist-gamemode\heist-Gamemode\bin\x86\Release]]></path>
  </plugin>-->
  
  <!-- Worlds -->
  <!--<plugin protocol="directory" enabled="True" writeable="False" name="City1">
    <path><![CDATA[\\MARTIN-PC\Users\Martin\Documents\Heist2\City1\City1\bin\Release]]></path>
  </plugin>-->
  <!--<plugin protocol="directory" enabled="True" writeable="False" name="Heist Tutorial">
    <path><![CDATA[\\MARTIN-PC\Users\Martin\Documents\Heist2\HeistTutorial\HeistTutorial\bin\x86\Release]]></path>
  </plugin>-->
  <!--<plugin protocol="directory" enabled="True" writeable="False" name="Base-TrainGeneration">
    <path><![CDATA[\\MARTIN-PC\Users\Martin\Documents\Heist2\Base-TrainGeneration\Base-TrainGeneration\bin\Release]]></path>
  </plugin>-->
  
  <!-- Content -->
  <plugin protocol="directory" enabled="True" writeable="False">
    <path><![CDATA[\\MARTIN-PC\Users\Martin\Documents\Heist2\Default-Shaders\ContentBuilderGame\bin\x86\Release]]></path>
  </plugin>
  <plugin protocol="directory" enabled="True" writeable="False">
    <path><![CDATA[\\MARTIN-PC\Users\Martin\Documents\Heist2\Default-Music]]></path>
    <PostPull>
      <Regex action="delete"><![CDATA[.*\\.hg.*]]></Regex>
      <Regex action="delete"><![CDATA[.*\\.git.*]]></Regex>
    </PostPull>
  </plugin>
</plugins>
```