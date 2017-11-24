## Prerequisites
1. You have already successfully created a bot under dev.botframework.com. ([Go to step](https://github.com/MrCrunsh/CortanaSkillsLab/wiki/First-steps-of-creating-a-Bot-(Node.JS)))
1. You have already successfully publish your Bot? ([Go to step](https://github.com/MrCrunsh/CortanaSkillsLab/wiki/Publish-your-Bot))
1. You have already successfully add Cortana channel to your Bot? ([Go to step](https://github.com/MrCrunsh/CortanaSkillsLab/wiki/Add-Cortana-Skill))

## Based on
This section is based on the [documentation](https://docs.microsoft.com/en-us/bot-framework/nodejs/bot-builder-nodejs-cortana-skill).
Please visit this site for more information or deeper learning.

## Adding speech to your bot
You can add speech to your bot in two ways:

### First option:
Use **session.say** method to speak to the user, in place of **session.send**.

    session.say(displayText: string, speechText: string, options?: object)

Example:

    // Have Cortana read plain text
    session.say('This is the text that Cortana displays', 'This is the text that is spoken by Cortana.');

The **inputHint** property helps Cortana to indicate whether your bot is expecting input. 
If you're using a built-in prompt, this value is automatically set to the default of **expectingInput**.

    // Add an InputHint to let Cortana know to expect user input
    session.say('Hi there', 'Hi, what’s your name?', {
        inputHint: builder.InputHint.expectingInput
    });

### Second option: Prompts
In addition to using the **session.say()** method you can also pass text or SSML to built-in prompts using the **speak** and **retrySpeak** options.

    builder.Prompts.text(session, 'text based prompt', {                                    
        speak: 'Cortana reads this out initially',                                               
        retrySpeak: 'This message is repeated by Cortana after waiting a while for user input',  
        inputHint: builder.InputHint.expectingInput                                              
    });

## Now lets take a look on our [EchoBotTemplate](https://github.com/MrCrunsh/CortanaSkillsLab/tree/master/EchoBotTemplate)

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

### These is our standard bot code.   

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


### Let us now implement the learned. We expand our code with some new stuff:

We change these lines:

    // Receive messages from the user and respond by echoing each message back (prefixed with 'You said:')
    var bot = new builder.UniversalBot(connector, function (session) {
        session.send("You said: %s", session.message.text);
    });

to create a simple "ask your name" - Skill:

    var bot = new builder.UniversalBot(connector, [
        function (session) {
            session.say("Welcome to the Cortana Skill Bot.");
            session.say('Hi there', 'Hi, what’s your name?', {
                inputHint: builder.InputHint.expectingInput
            });
        },
        function (session, results) {
            session.say("Nice to meet you {$results.response}. My Name is Cortana!");
            session.endDialog();
        }
    ]);

## The complete code
You can find the complete code [here](https://github.com/MrCrunsh/CortanaSkillsLab/tree/master/CortanaBotSample)

## Finish
Now restart your Bot with `CTRL+C` and then `node app.js`.

Congratulations! You have successfully created your own Cortana skill!