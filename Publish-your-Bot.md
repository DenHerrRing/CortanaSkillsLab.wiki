## Prerequisites
1. You have already successfully created a bot under dev.botframework.com. ([Go to step](https://github.com/MrCrunsh/CortanaSkillsLab/wiki/First-steps-of-creating-a-Bot-(Node.JS)))

## Create - Procedure
1. Login on [Bot Framework Webpage](https://dev.botframework.com/) with your Microsoft ID.
2. Navigate to My bots and klick **_Create a bot_** - Button

![Create-Bot-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/bot1.png)

3. Klick **_Create_** - Button
4. Now you can chose between **_Create a new SDK bot hosted in Microsoft Azure_** and **_Register an existing bot built using Bot Builder SDK._**

We take **_Register an existing bot built using Bot Builder SDK_**, because our Bot will run on a Raspberry Pi

## _Tell us about your bot_
Now we can save some information about our bot.

![Name-Bot-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/bot2.png)

### Configuration- Section

![Configuration-Bot-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/bot3.png)

This is our important Section. Everytime when we restart / start Ngrok, we need to copy the Ngrok-URL and paste it to our **_messaging endpoint_**.
How we can start and use [Ngrok](https://github.com/MrCrunsh/CortanaSkillsLab), we will see later.

![Register-Button-Bot-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/bot6.png)

In a new Windows you will see your **_App-Name_** and your **_App-ID_**.
Please keep your App-ID and App-Password in a seperate form. If you will lose this informations, you just can delet your Bot and create a new one of it.

![Register2-Button-Bot-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/bot7.png)

Now klick button to get your App-Password and go by button back.

Now save this data into your .env file.

### Analytics - Section

![Analytics-Bot-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/bot4.png)

This Section is for enable Analytics for your bot via Azure Application Insights.
Important: This feature you can only use, if you selected **_Create a new SDK bot hosted in Microsoft Azure_** on previous Site.
We dont need this option, because our Bot will run on a Respberry Pi.

### Admin - Section

![Analytics-Bot-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/bot5.png)

This Section is for enable Analytics for your bot via Azure Application Insights.
Important: This feature you can only use, if you selected **_Create a new SDK bot hosted in Microsoft Azure_** on previous Site.
We dont need this option, because our Bot will run on a Respberry Pi.

## Register your bot 
To register your bot with Microsoft and generate a new App ID and password, you must klick on the **_Create Microsoft App ID and password_** - Button in Configuration - Section


## Finish
Now your bot is ready to work! Upload your files on your Raspberry and start your Bot with `node app.js`.