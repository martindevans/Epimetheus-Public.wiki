In the Epimetheus Engine plugins drive everything, gameplay, behaviours, entities, content and menus are all supplied entirely from plugins. Plugins supply things to the engine in two ways:

#### 1. Scripts

Scripts are code which the engine loads into itself when the game starts. Scripts can define new entities, behaviours, gamemodes and other "programmed" elements. Scripts are _Opt In_ - To load new scripts into the engine you must build a new C# assembly using the EpimetheusPlugins assembly (which supplies base classes for various things) and then tell the engine to load your dll/exe in the config file.

#### 2. Content Files

Content is, simply, anything that the engine uses which isn't code. Textures, sound effects, shaders, 3d models and html/css/javascript files for menus. Content is _Opt Out_ - Every file in a plugin is automatically included as content unless you specifically tell the engine to ignore something in the config file.