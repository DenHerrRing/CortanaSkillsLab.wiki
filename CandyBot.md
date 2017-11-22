## Let's put all stuff together
Now we have a look on the app.js file of the CandyVendorBot.

### Install Node Package Manager

Run these commands as we learned in [Create a simple Node.JS Bot](First-steps-of-creating-a-Bot-(Node.JS)) - Part.

    npm install --save botbuilder
    npm install --save restify
    npm install --save dotenv
    npm install --save rpio

### Requirements
We need some requirements to run our Skill

    require('dotenv').config();
    var restify = require('restify');
    var builder = require('botbuilder');
    var rpio = require('rpio');

### Raspberry Pi Setup

    //Setup Pi GPIOs
    rpio.open(12, rpio.OUTPUT, rpio.HIGH);

    //Give Candy-Function
    function giveCandy(){
        rpio.msleep(2000);
        rpio.write(12, rpio.LOW);
        rpio.msleep(500);
        rpio.write(12, rpio.HIGH);
    }

We set up the GPIO Pin 12. `rpio.msleep` is a delay in milliseconds. I wrote a funktion `giveCandy` to have a simple entriepoint to use these code on several points in these Bot.    

### Restify Server
We will need our Restify Server. We get it with these code:

    // Setup Restify Server
    var server = restify.createServer();
    server.listen(process.env.port || process.env.PORT || 3978, function () {
        console.log('%s listening to %s', server.name, server.url); 
    });

### Bot Connector
We also need our chat connector for communicating with the Bot Framework Service.

    var connector = new builder.ChatConnector({
        appId: process.env.MICROSOFT_APP_ID,
        appPassword: process.env.MICROSOFT_APP_PASSWORD
    });

### Set the route (messaging endpoint)

    // Listen for messages from users 
    server.post('/api/messages', connector.listen());

### The Bot
Here we can use for our first steps a simple waterfall pattern like this:

    var bot = new builder.UniversalBot(connector, [
        function (session) {
            session.say("Welcome to the CandyBot.", "Welcome to the CandyBot.");
            builder.Prompts.text(session, "What's your name?", {                                    
                speak: "What's your name?",                                               
                retrySpeak: "Hey, wake up! What's your name?",  
                inputHint: builder.InputHint.expectingInput                                              
            });
        },
        function (session, results) {
            session.dialogData.name = results.response;
            builder.Prompts.text(session, (session.dialogData.name + ", do you want some Candy?"), {                                    
                speak: session.dialogData.name + ", do you want some Candy?",                                               
                retrySpeak: "Hey, wake up! Do you want some Candy?",  
                inputHint: builder.InputHint.expectingInput                                              
            });
        },
        function (session) {
            session.say("Ok " + session.dialogData.name + " here is your candy!", "Ok " + session.dialogData.name + " here is your candy!");
            session.endDialog();
            giveCandy();
        }
    ]);

You see our `giveCandy()`-function after `session.endDialog`.    


## Start sequence 
1. Connect to your Raspberry Pi via SSH or VNC to work on a terminal
1. Pull the [CortanaSkillsLab](https://github.com/MrCrunsh/CortanaSkillsLab) from github.

    `git clone https://github.com/MrCrunsh/CortanaSkillsLab.git`

1. Change your Folder

    `cd /CortanaSkillsLab/CandyVendorBot`

1. Start the Bot

    `node app.js`

1. Start Ngrok

    `./ngrok http 3978`

1. Change your messaging endpoint - [Bot Dashboard](https://dev.botframework.com/bots) 

1. Call your Bot by using Cortana. Speak:

    `Hey Cortana, tell [BotInvocationName] hello.`

1. Follow the instructions by Cortana 