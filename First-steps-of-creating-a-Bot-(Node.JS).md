## Prerequisites
**Note**: I assume that a Raspberry Pi is already set up and [Node.js](https://nodejs.org/en/) is installed.
1. Create a directory for your bot.
2. From a command prompt or terminal, navigate to the directory you just created.
3. Run the following npm command:

    npm init

Follow the prompt on the screen to enter information about your bot and npm creates a **package.json** file that contains the information you provided.


## Install the SDK and Restify
Next, install the Bot Builder SDK and Restify for Node.js by running the following npm command:

    npm install --save botbuilder
    npm install --save restify

## Your app.js File
Create a file called app.js and copy the following content into it:

    var restify = require('restify');
    var builder = require('botbuilder');

    // Setup Restify Server
    var server = restify.createServer();
    server.listen(process.env.port || process.env.PORT || 3978, function () {
       console.log('%s listening to %s', server.name, server.url); 
    });

    // Create chat connector for communicating with the Bot Framework Service
    var connector = new builder.ChatConnector({
        appId: process.env.MICROSOFT_APP_ID,
        appPassword: process.env.MICROSOFT_APP_PASSWORD
    });

    // Listen for messages from users 
    server.post('/api/messages', connector.listen());

    // Receive messages from the user and respond by echoing each message back (prefixed with 'You said:')
    var bot = new builder.UniversalBot(connector, function (session) {
        session.send("You said: %s", session.message.text);
    });

## Your .env File
Create a file called .env and copy the following content into it:

    MICROSOFT_APP_ID='YOUR-APP-ID'
    MICROSOFT_APP_PASSWORD='YOUR-APP-PASSWORD'

##Start the bot
Enter the following code in your terminal:

    node app.js

Now your Bot is running and echoing each massage back and looks like:

    BotFolder
    --node_module
    --.env
    --app.js
    --package.json

***
## Files on GitHub
https://github.com/MrCrunsh/CortanaSkillsLab/tree/master/EchoBotTemplate