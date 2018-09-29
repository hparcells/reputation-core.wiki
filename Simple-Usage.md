# Simple Usage
Make sure to run `npm install reputation-core` to install the module, and require it using `const BotCore = require('reputation-core');`. Below is an example index.js.

**index.js**
```js
const BotCore = require("reputation-core");

let bot = new BotCore({modulePath: "modules", token: "ABCDEF"});

bot.on('ready', () => {
    console.log("Logged in as ${bot.client.user.tag}");
});
```
Where modulePath is the path to all the command modules, and token is your bot token. **Keep your token secret and use a module such as dotenv or something similar!**

---

Below is an example module file inside of the modules folder.

**modules/ping.mod.js**
```js
exports.id = "ping";
exports.onLoad = api => {
    api.commands.add("ping", (msg) => {
	msg.channel.send(':ping_pong: Pong!');
    });
};
```
Be sure to have the `.mod.js` file extenstion.