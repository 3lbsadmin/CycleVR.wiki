Welcome to the CycleVR wiki!

Comming soon!

To save you from doing all the research here are the sites.


There are many ways to hook your own exercise bike to one of the CycleVR game.   Its simple we have to some way get the rotation to the device.  

You could make arduino with a pushbutton and that would send a signal to your device.  But a bike would be much more fun.

Earlly inspiration for this project. 

This site here has an awesome of getting the wheel rotation of bike using an Infrared Sensor.  
https://pauldyan.wordpress.com/2016/01/24/my-vr-bike/

The goal here is to set up the board to communcate to your device and the game.
Feather Development board


What I liked about the board is that it had everything we need.  Its supports a Lipo battery so i didnt have to attach a power cable to the exercise bike!

https://www.adafruit.com/products/2829

Adafruit also has this great app to Make sure you put the latest firmware on your board.  Who knows how long it was sitting on the shelf.
https://play.google.com/store/apps/details?id=com.adafruit.bluefruit.le.connect&hl=en

https://learn.adafruit.com/adafruit-feather-32u4-basic-proto/using-with-arduino-ide


Library
https://github.com/adafruit/Adafruit_BluefruitLE_nRF51

First run a blink test that comes with Arduino ide.  Its a good idea to run this test with any new microcontroller.

Than run this test. 
bleuart_datamode.ino
https://github.com/adafruit/Adafruit_BluefruitLE_nRF51/tree/master/examples/bleuart_datamode


You should now be able to find 



feathertester


Arduino 101 board
Coming soon!  Arduino 101 board comes with Bluetooth LE on board.   In the future I will get that to work. 

https://www.arduino.cc/en/Tutorial/Genuino101CurieBLEButtonLED
https://www.arduino.cc/en/Reference/CurieBLE


