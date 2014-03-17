Creating a new plugin is very simple:

1. Before you do any modding, check the file
 > C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus\Configuration.ini

 and ensure that the value for "force_delete_data_startup" is "False". If set to true the engine will delete *all* configuration and plugin settings and use the defaults every single time it is started.

2. Create a new directory for your plugin, for this example I shall use:
 > C:\Projects\MyPlugin

