## What is Ngrok
ngrok exposes local servers behind NATs and firewalls to the public internet over secure tunnels.

![ngrok-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/ngrok.png)

## How it works
You download and run a program on your machine and provide it the port of a network service, usually a web server.

It connects to the ngrok cloud service which accepts traffic on a public address and relays that traffic through to the 

ngrok process running on your machine and then on to the local address you specified.

## Let's use ngrok

### Download Sources
1. Switch to your Raspberry Pi via SSH or VNC.
1. Use the `wget`command:

    sudo wget https://bin.equinox.io/c/4VmDzA7iaHb/ngrok-stable-linux-arm.zip

1. Unzip ngrok:

    sudo unzip /path/to/ngrok-stable-linux-arm.zip

### Run it

    ./ngrok http 3978

![ngrok-terminal1-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/ngrok1.png)    

Note: We set up in our `app.js` the port of our bot on 3978. So we must setup our ngrok port as the same.   

### Pic up some informations from ngrok window

![ngrok-terminal2-Image](https://github.com/MrCrunsh/CortanaSkillsLab/blob/master/_images/ngrok2.png)   

+ **Session Status**: If you got any trouble, the session status will stay offline. So if you see that it is online, everthing works fine
+ **Forwarding**: Here you can see your **messaging endpoint**. So fill it out on your [Bot-Dashboard](https://dev.botframework.com/bots). 

**Note**: Do you remember? Look here: [Publish your Bot - Configuration](https://github.com/MrCrunsh/CortanaSkillsLab/wiki/Publish-your-Bot)

### Informations
Please dont close the terminal window or ngok will stop. Keep it alive!

## Sources
+ Picture: [ngrok.png](https://ngrok.com/product)
+ Text __What is Ngrok__, __How it works__: [ngrok product page](https://ngrok.com/static/img/demo.png)