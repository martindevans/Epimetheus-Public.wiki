Plugins.xml is a file which tells the engine what plugins to load and where to load them from. It is located at:

 > C:\Users\\**{Username}**\AppData\Roaming\Epimetheus_Debug\Data\Plugins.xml

To install a new mod you just have to place an entry into this file, when the game starts it will parse the file and load every plugin. The XML to load a plugin looks like this:

```
<plugin protocol="\\*{How To Load The Plugin}\\*" enabled="True | False" writeable="True | False">
  <path>{Where To Get The Plugin From}</path>
</plugin>