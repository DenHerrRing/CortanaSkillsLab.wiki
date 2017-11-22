## What is rpio?
rpio is a high performance node.js addon which provides access to the Raspberry Pi GPIO interface, 

supporting regular GPIO as well as i²c, PWM, and SPI.

## Compatibility
+ Raspberry Pi Models: A, B (revisions 1.0 and 2.0), A+, B+, 2, 3, Zero.
+ Node.js Versions: 0.8, 0.10, 0.12, 4, 5, 6, 7, 8

## Add [rpio](https://www.npmjs.com/package/rpio)

    npm install rpio --save

To activate these changes run the following command

    npm install

## Basic commands
Add at the header of your `app.js` file these requirement

    var rpio = require('rpio');

### rpio.open(pin, mode[, option])
+ `rpio.INPUT`: pin is input (read-only).
+ `rpio.OUTPUT`: pin is output (read-write).
+ `rpio.PWM`: configure pin for hardware PWM.    

### Read a pin
The pin-number of reading pin is __11__

    rpio.open(11, rpio.INPUT);
    console.log('Pin 11 is currently set ' + (rpio.read(11) ? 'high' : 'low'));  

### Write a pin
The pin-number of writing pin is __12__

    rpio.open(12, rpio.OUTPUT, rpio.LOW);

## More information
You can find here the [documentation](https://www.npmjs.com/package/rpio).