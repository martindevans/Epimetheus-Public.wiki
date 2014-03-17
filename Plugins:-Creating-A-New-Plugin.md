Creating a new plugin is very simple:

1. Before you do any modding, check the file
 > C:\Users\MY_USERNAME\AppData\Roaming\Epimetheus_Debug\Configuration.ini

 and ensure that the value for "force_delete_data_startup" is "False". If set to true the engine will delete *all* configuration and plugin settings and use the defaults every single time it is started.