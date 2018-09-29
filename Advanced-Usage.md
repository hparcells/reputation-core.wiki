# Advanced Usage
If you are using a prefix for your bot such as `!` or `p!`, you could consider using a separate JSON file for storing this. The below is an example of how to do this.

**index.js**
```js
const BotCore = require("reputation-core");
const fs = require("fs");

let config = Object.assign({
    modulePath: "modules",
    token: "ABCDEF"
}, JSON.parse(fs.readFileSync("config.json")));
let bot = new BotCore(config);

bot.on('ready', () => {
    console.log("Logged in as ${bot.client.user.tag}");
});
```

**config.json**
```json
{
    "commandPrefix": "!"
}
```

Now all the commands you add will detect the prefix.