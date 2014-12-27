_Config.ini is the only required file in a plugin, it must be in the root directory of a plugin. An ini file is a very simple key/value file, with the format key=value. Possible keys:

 - id (required)
  - A [GUID](http://www.guidgenerator.com/) which uniquely identifies this Plugin
* author (optional) -> The name of the author of this plugin
* category (optional) -> A category for this plugin
* ignorefile (optional) -> The name of a file (relative to the plugin root) which contains a list of regexes. Files which match any regex in the file will be ignored.
* ignore (optional) -> A regex which makes the engine ignore any file paths it matches. Overwritten by ignorefile so don't bother use both.
* load (optional) -> A path to a file (exe or dll) which will be loaded into the scripting sandbox and scanned for scripts