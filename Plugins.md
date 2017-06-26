Creating plugins is a very simple task. To create your first plugin, create a folder in the plugins folder of your local copy of Cast. The name of this folder doesn't matter, but it's recommended to make it the name of your plugin.

Once you've made your folder, create a json file titled `plugin.json` and paste the following into the file:
```json
{
    "bundleID": "your.bundle.identifier",
    "main": "plugin.js",
    "commandsPath": null,
    "disabledByDefault": false,
    "version": "0.0.1",
    "dev": false,
    "dm": false
}
```
Change your bundle identifier to the bundle identifier you would like to use for your plugin. It is important that you do not change this bundle identifier after you have chosen it, as it is used for database allocation and per-guild plugin disabling.

Now, create a script in your folder titled `plugin.js`. You can change the name of this script, but for the purposes of this documentation we will call it `plugin.js`. If you change the title, make sure you change the `main` attribute of the `plugins.json` file.

In your newly created `plugin.js`, copy and paste the following skeleton code into your file.
```js
const CastAPI = require('castapi')

class Plugin extends CastAPI.Plugin {
  constructor (client, metadata, _path) {
    super(client, metadata, __dirname)
    this.on('message', message => this.log(message.content))
  }
}

module.exports = Plugin
module.exports.events = ['message']
```
In case you didn't notice, plugins inherit the same events as discord.js clients do. The reason for mirroring events instead of doing `client.on(...)` is so that guild administrators can easily toggle your plugin, stopping it in its tracks (for the desired guild.)

If you noticed the `module.exports.events = ...` at the bottom of the script, the reason for it is to tell Cast what events you are listening on. It is done this way for simplicity and to prevent crazy and confusing code in the CastAPI. Make sure that any events you are listening on are entered into the `events` export, otherwise they will not be called.

Now you have a fully-operational plugin (sort-of)! Head on over to the [commands](#) page to get started on plugin commands.

> **Variables**  
> The following variables are defined in all plugin instances:  
> `this.client` A reference to the [client](https://discord.js.org/#/docs/main/stable/class/Client) class.  
> `this.metadata` A reference to the plugin metadata, which is equivalent to your `plugins.json` file.  
> `this.managers` An object containing your [commands manager](#), if present, accessible as `this.managers.commands`  
> `this.logger` A reference to the [logger](#)

> **Methods**  
> The following methods are defined in all plugin instances:  
> `this.log(message, error = false)` Self-explanatory  
> `this.logError(error)` A method that takes Error variables and logs them to the STDOUT

***

# Commands

To create a command, create a directory in your plugin folder titled "Commands". Update the `commandsPath` field in your `plugin.json` with a string titled "Commands" or whatever you decided to name your commands directory.

Inside of your Commands folder, create a file titled `mycommand.js` and paste the following code into the file:
```js
const CastAPI = require('castapi')
const CastCommand = CastAPI.Command
const CastEmbedFactory = CastAPI.EmbedBuilder

module.exports = class extends CastCommand {
  execute (message, response, args) {
    var embed = CastEmbedFactory.createSuccessEmbed('Hello world!', {title: 'Hello world!!!!!!'})
    response.reply('', embed, false)
  }
}
```

Now, in the same directory, create a file titled 'commands.json' and paste the following JSON into it:
```json
{
    "categories": {
        "Hello World!!": [
            {
                "file": "mycommand",
                "command": "mycommand",
                "aliases": ["mc"],
                "args": null,
                "plugin": "your.bundle.identifier",
                "dm": false
            }
        ]
    }
}
```

> **Note: The plugin field of the commands.json will be removed soon.**

There you go! You now have a functioning command. Take a look at the [api](#) to learn what you can do from here.