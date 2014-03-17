Creating a new plugin is very simple:

1. Before you do any modding, check the file
 > C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus\Configuration.ini

 and ensure that the value for "force_delete_data_startup" is "False". If set to true the engine will delete *all* configuration and plugin settings and use the defaults every single time it is started.

2. Create a new directory for your plugin, for this example I shall use:
 > C:\Projects\MyPlugin

3. Put a file called *_Config.ini* in the plugin directory and fill it in


 > ; Generate a new GUID [here](http://www.guidgenerator.com/)
 > id=########-####-####-####-############
 > ; Put your name here
 > author=Martin Evans
 > ; This is a human readable category, use whatever you feel appropriate
 > category=content
 > ; We'll get to what this means in a second
 > ignorefile=epimetheus.ignore