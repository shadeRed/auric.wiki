
# auric

*an open source module based Discord.js bot engine/framework*

to get started, simply run `npm install -g auric` in the command-line which will install both the auric engine itself and the cli tools that come along with it. you can then simply type `auric` into the command-line to get a list of everything you can do with it.

auric as of the time of publishing it, was written entirely by me. with that said, there's probably a plethora of bugs that may need to be squashed, but I see vast potential in this project and I encourage you to come check it out and even help me continue to build it :)

in addition to this, the engine is largely decentralized in terms of development. auric is only as powerful as the modules that are written for it, so I'd say that the development of said modules are actually more important than the development of auric. I did however write a ["base" module](https://github.com/shadeRed/auric-base-module) for auric which gets cloned to your auric bot whenever you initialize a new bot via the auric cli tools. this module utilizes the full functionality of what is possible with auric, so it's a reference for when you're building your own modules.

I will try to outline the functionalities of auric itself. proper documentation would (hopefully) be soon to follow.

## file structure
### `index.js`
the entry point to the bot. all it does is run `src/bot.js` as a child process which is pretty redundant, it's planned to be expanded to include something that would take advantage of it's elevated state as the master parent process such as a remote updater or something.

### `bot.json`
the general config for the bot which is generated upon using the cli tools to initialize a new bot. the schema for `bot.json` is as follows:
```json
{
	"name": "<bot name>",
	"token": "<bot token>",
	"version": "<version>",
	"description": "<description>",
	"tags": [],
	"author": "<author>"
}
```
*`description`, `tags`, and `author` aren't currently used but potential implementation of some kind is planned*

### `src/shard.js`
the instance of a bot. everything in here directly controls what the bot does. and this is *shard friendly* meaning that you don't need to make any modifications regardless of whether or not it's using the Discord.js sharding manager.

### `src/bot.js`
this is ran only once and is pretty much the entry point to your bot. if sharding is enabled, it initializes a sharding manager using `src/shard.js`. and if it's not, it just spawns a child process to run `src/shard.js`

## configuration files

### `src/config/colors.json`
I got really bored one day so I completely overhauled the console interface with colors. and this is the result of that. it's a series of values that have corresponding rgb(like) values which is a 3 element array where each element represents the corresponding rgb value, but due to console limitations, the rgb spectrum is limited to only 0-5 for each element. a few values have 2 element arrays instead of 3, and I believe this is to incorporate more in-depth grayscale, but I honestly forgot how it's organized. it make more sense to just show the default config rather than the schema, so here it is:
```json
{
	"ready": [1, 2, 5],
	"success": [0, 5, 1],
	"warning": [5, 5, 1],
	"error": [5, 1, 1],
	"log": [2, 5, 5],
	"highlighting": {
		"string": [5, 2, 1],
		"number": [5, 2, 4],
		"boolean": [4, 3, 1],
		"special": [0, 2, 5],
		"regexp": [4, 0, 0],
		"date": [0, 5, 4],
		"undefined": [2, 10],
		"null": [2, 10],
		"name": [2, 18]
	}
}
```

### `src/config/data.json`
this is just for database connectivity as all it does is define the `host` and `port` of a database. and the schema:
```json
{
	"host": "<host>",
	"port": "<port>"
}
```

### `src/config/defaults.json`

this config file defines what you want the default attributes of a guild, user, etc. every time auric detects something new such as a message from someone who isn't in the database, it clones the corresponding data from this config and assigns it to them as a default. this is the default file:
```json
{
	"guild": {
		"prefix": "?",
		"whitelist": {},
		"blacklist": {},

		"colors": {
			"accent": "#FCFB88"
		},

		"options": {
			"errors": {
				"unknownCommands": false
			}
		},

		"members": {}
	},

	"user": {
		"cooldowns": {}
	},

	"member": {}
}
```

### `src/config/main.json`
there isn't much here besides the "bot master" user id:
```json
{
	"master": "[your discord user id here]"
}
```

### `src/config/options.json`
this contains several properties associated with how the bot is ran including sharding and how logs are handled. and here's the default config:
```json
{
	"sharding": false,
	"logs": {
		"showOriginFile": false,
		"errorWeight": 1,
		"warnWeight": 1,
		"infoWeight": 1
	}
}
```

## cores

auric has all of it's "core" components put into the `src/core` folder and aptly named "cores"

### `src/core/colors.js`
this handles all of the console colors (arguably pretty useless but also pretty neat)

### `src/core/command.js`
this is the heart of auric. the only thing that may be more important than `src/shard.js`. this manages every command that has been loaded and offers many very useful methods for checking whether the user has permission, printing out the syntax, etc. this **does not** parse commands. I don't know if it was a weird design decision or not, but user input is actually all entirely handled by modules. the auric base module includes a command parser and everything that you'll need to get started, so that should be fine.

### `src/core/syncFs.js`
I think I wrote this because I wanted file io to be asynchronous but I didn't like how the built in node `fs` module didn't have async functions that returned promises. so I just wrote my own. I don't know if this is bad practice or whatever, but it works I guess.

### `src/core/utils.js`
this is pretty much a custom implantation of node's `util` library which I used to globally overwrite the console methods (not sure whether I *should* do that, but oh well)

## modules

every and all modules that's installed to your auric bot will be located inside `src/modules`. each module is sort of a "self-contained" unit, as in each module is/can be an npm project which would make npm dependency handling a lot easier.

## module file system

### `/src/modules/<your_module>/permissions.js`
this is a node module that includes any "permission flags" associated with your module. each permission endpoint is defined as a function which gets ran every time that permission is checked. and it then returns an object that tells the parser whether the user has permission, whether the bot has permission, and whether the user is a bot master.

*here's an example:*
```js
module.exports = {
	SOME_PERM: {
		PERM_ENDPOINT: async function(permission, passthrough) {
			// passthrough is a "god object" that contains
			// everything related to the given context
			let toReturn { userPerms: true, botPerms: true, master: false }
			if (passthrough.user.username == "red;") { toReturn.userPerms = true }
			return toReturn;
		}
	}
}
```

*permissions will be explained further in the documentation, but essentially, a command may have a permission flag attached to them such as `SOME_PERM.PERM_ENDPOINT` which then recursively goes through the defined permissions and gives the function the context which then returns the result. this system can however be very flexible. if a command has the permission `SOME_PERM.PERM_ENDPOINT.ANOTHER_PERM`, it still runs the `SOME_PERM.PERM_ENDPOINT` permission, but it defines that `permission` variable as the rest of the provided permission so you can include dynamic permissions that way.*

### `src/modules/<your_module>/gets.js`
this file has a very specific use-case as it just defines a tree of functions that a server owner for example would be able to use to get various configuration variables that may be assigned to their server. an example may look like:
```js
module.exports = {
	init: function(imports) {
		// this gets ran upon loading the module
		// which would be used for maybe dynamically
		// generating a tree of get functions
	},

	gets: {
		something: {
			permissions: ['GUILD.MANAGE']
			somethingElse: {
				function: function(imports) {
					return "something else";
				}
			}
		}
	}
}
```
in this example, if the server owner tries to access the `something.somethingElse` property, it returns `"something else"`. where as if a normal user attempts to retrieve that property, they would be met with an error because they don't have the `GUILD.MANAGE` permission.

### `src/modules/<your_module>/sets.js`
much like `gets.js`, `sets.js` is used to do the opposite. it's used to set certain properties instead of read them. an example of this would be:
```js
module.exports = {
	init: function(imports) {
		// same idea as in gets.js where you could
		// potentially dynamically generate a
		// tree of set functions
	},
	
	sets: {
		guild: {
			prefix: {
				permission: ['GUILD.MANAGE'],
				type: 'string',
				function: function(input, imports) {
					imports.local.guild.prefix = input;
					return input;
				}
			}
		}
	}
}
```
in this example, the server owner could set the bot prefix using the `GUILD.PREFIX` path and supplying a string. the type implements the exact same parser that's used with commands which means that it can reference any [command parameters](#srcmodulesyour_moduleparameters) that you define.

### `src/modules/<your_module>/commands/`
this is a folder that contains all of your commands associated with your module. this folder recursively loads commands as long as they are somewhere within the file tree in that folder. so you can use any file tree to organize your commands without there being any issue loading them. the structure of individual commands is documented further down the documentation (or [here](#commands))

### `src/modules/<your_module>/daemons/`
this folder contains all of the "daemons" associated with your module. a daemon is just a node module that exports a single function which gets ran once upon startup, and is typically used to launch background processes. here's an example of what a daemon may look like:
```js
module.exports = function(imports) {
	imports.client.on('message', function(message) {
		// every time someone sends a message,
		// log it to the console
		console.log(message.content);
	});
}
```

### `src/modules/<your_module>/parameters/`
this folder contains all of the "command parameters" associated with your module. essentially, whenever a user runs a command, after the user passes the permission checks, it then verifies that the user provided a "sufficient" string of text, and parameters are how the parser determines that. a command parameter is just a node module that exports a single function and returns whether or not the inputted text meets the requirements along with physically replacing the value with something else if needed. an example of this would be:
```js
module.exports = function(input, passthrough) {
	let  output = { pass: true }
	if (input.toLowerCase() == 'true') { output.value = true }
	else  if (input.toLowerCase() == 'false') { output.value = false }
	else { output.pass = true; output.value = null }
	return  output;
}
```

this is an example of a parameter that would check whether the segment of text provided was either true or false. and if it is, it sends back the literal corresponding boolean value which then replaces the inputted text before it gets sent to the command. this whole process will be documented even further in the [commands section](#command)

## commands

### overview
commands are arguably the most complex element of auric. but the way commands are parsed is completely up to which ever module you're using to handle it, so this documentation is going to go off of the auric base module's implementation.

### structure
each command is represented by a single .js file which is located somewhere in your modules `/commands/` folder. what you name the file is what it's referred to as internally and then used by the user. you can however include aliases that your command can also go by.

all the command file does is export an object that contains both configuration and functions.
this would be how the config of the command would be organized:
```js
module.exports = {
	config: {
		permissions: [],
		description: "your command description here",
		hidden: false,
		nsfw: false,
		aliases: ['somealias'],
		tags: ['test'],
		params: [
			{ type: 'string', required: true, name: 'param1' },
			{ type: 'number', required: false, name: 'param2' }
		]
	},
	
	command: ...
}
```
* `config.permissions` is an array of permissions that the user needs in order to run the command in any capacity
* `config.description` is just the description of the command
* `config.hidden` is a boolean denoting whether a command is "hidden" or not. a hidden command can still be ran but it won't appear in any help menus
* `config.nsfw` is a boolean denoting whether a command is "nsfw" (not safe for work) or not. nsfw commands can only be successfully ran in Discord nsfw text channels
* `config.aliases` is an array of strings which are names that a user can use instead of the actual command name
* `config.tags` is an array of strings which are different "categories" that the command can be grouped under
* `config.params` is an array (or 2-dimentional array) of command parameters
	* `type` is what parameter type that parameter is
	* `required` is a boolean denoting whether a parameter is required or not
	* `name` is a string that is the name of the command (only used in a help menu)

after this config header, you would then define the actual command:
```js
module.exports = {
	config: ...
	command: function(imports, parameters) {
		imports.channel.send('test message');
	}
}
```
this is pretty self explanatory, but there are a few very very important things that I should mention. earlier in the command config documentation, I mentioned that `config.params` could be a 2-dimentional array. auric has a pretty "complex" way of processing commands. a command can actually have more than 1 function associated with it simply by having the `command` property in the object be an array of functions rather than just being a single function. but you can only do this if `config.params` is a 2-dimentional array of parameters as this array would determine which command function would be executed.

consider that you have a help command.  but you want many different uses such as:
* `?help [page]`
* `?help <command>`
* `?help <search terms> [page]`

*note that required parameters are denoted by < > and optional params [ ]*

instead of trying to figure out what the user is trying to do inside the confines of one single command function, you can split it up into several different functions.

those above parameters can be represented by the following array:
```js
[
	[ { type: 'number', required: false, name: 'page' } ],
	[ { type: 'command', required: true, name: 'command' } ],
	[ { type: 'string', required: true, name: 'search terms' },
	{ type: 'string', required: false, name: 'page' } ]
]
```
if you have 3 arrays of parameters, you need to have 3 functions in the command array. because the index of the parameter set that meets all the requirements is the index of whichever function gets ran. however, the order in which the parser checks parameter sets is a little backwards. every time this help command is ran, the command parser compares the users input with the bottom most parameter set, and if it doesn't meet the requirements, it does the same with the second parameter set, and then the same with the first. if it finds a parameter set that's valid, it runs the command function at the corresponding index.

*the parser is only doing this process backwards as to make commands look more "pleasing" and make more sense in a help command when you're viewing the syntax*

---
you've reached the end! all of this documentation is just scratching the surface and honestly isn't all that explanatory. you're probably gonna need to refer to the base module to actually see how these things work. either way, I have high hopes for this project and I hope you consider contributing and help be build this up and make it even better! (and maybe write better documentation for me)

but I digress. my Discord DMs are always open (red;#2787) so feel free to message me if you have any questions or just wanna chat