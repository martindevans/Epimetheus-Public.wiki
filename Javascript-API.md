The engine hosts a web server with a ReST API for various operations (e.g. loading new screens, manipulating lobbies); the Javascript API is a convenient wrapper around this API. All of the files are [AMD modules](http://requirejs.org/docs/whyamd.html), to use use them simply depend on them in your modules. For example:

    define(["epimetheus-base", "epimetheus-screens", "domReady!"], function (api, screens) {
        function ThisIsAPrivateFunction() { };

        return {
            PublicFunction: function() { }
        };
    });

## epimetheus-base

Basic game and API related operations.

##### BaseAddress
Field containing the base address of the API.

##### Port
Field containing the port of the API.

##### Url()
Function which returns the URL of the root of the API.

##### Exit()
Function which closes the entire game when called.

##### IsInGame()
Function which determines if this code is executing in game, or in some other browser.