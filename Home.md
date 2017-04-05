**Welcome to the CycleVR wiki!**

Do you have a stationary bike sitting in your garage? Have an itch to tinker? CycleVR games were built for the Maker community. With any Arduino compatible microcontroller, you can convert any stationary bike into a game controller! There are several ways to convert a bicycle into a game controller for one of our CycleVR game.   
<p><img src="http://www.eddiecarbin.com/wp/wp-content/uploads/2017/01/bike_group_web.png" alt="" width="674" height="421" />&nbsp;</p>
We have created two VR cycle games that you can play on an exercise bike.  A stationary bike. This was created to be a bicycle VR experience.

<table width="335">
<tbody>
<tr>
<td><img src="http://www.eddiecarbin.com/wp/wp-content/uploads/2017/01/SkyCycle-Icon512.png" alt="test" width="128" height="128" /></td>
<td>
<h1><strong>SkyCycle VR</strong></h1>
<p><a href="https://play.google.com/store/apps/details?id=com.threepounds.skycycle">Android Download Here!</a></p>
<p><a href="https://itunes.apple.com/pw/app/sky-cycle-vr/id1209324640?mt=8">IOS Download Here!</a></p>
</td>
</tr>
<tr>
<td><img src="http://www.eddiecarbin.com/wp/wp-content/uploads/2017/01/roadcycle_icon_512.png" alt="test" width="128" height="128" /></td>
<td>
<h1><strong>RoadCycle VR</strong></h1>
<p><a href="https://play.google.com/store/apps/details?id=com.threepounts.RoadCycle">Android Download Here!</p>
<p>IOS Coming Soon!</p>
</td>
</tr>
</tbody>
</table>


The goal here is to set up the board and a sensor to communicate to your VR device using Bluetooth LE.

<p><img style="display: block; margin-left: auto; margin-right: auto;" src="http://www.eddiecarbin.com/wp/wp-content/uploads/2017/01/system-diagram.png" alt="system" width="637" height="343" />&nbsp;</p>



bike - sensor - microcontroller - bluetooth.


***

What do you need?

Bicycle

The bicycle is the most important part of the project you have a choice for setting up a bike.  The goal is to send a signal of the user the pedal motion.  You could make an Arduino project with a simple pushbutton.  When pressed it would send a signal to your mobile device.  But a bike would be much more fun.


<p>Here are few examples of bikes we converted for CycleVR.<br /><a href="https://github.com/3lbsadmin/CycleVR/wiki/Upright-Bike-with-Pulse">Upright Bike</a><br /><a href="https://github.com/3lbsadmin/CycleVR/wiki/Folding-Exercise-Peddler">Folding Exercise Peddler</a></p>

***

The sensor

Hall Effect Sensor
 Hall effect sensor is a common sensor you will find in most exercise bikes.  You will find examples pages.   

Every inexpensive bike you find with a computer has two wires that come from the wheel.  usually, this is connected to a hall effect sensor.  

<table style="height: 150px;" width="500">
<tbody>
<tr>
<td><img src="http://www.eddiecarbin.com/wp/wp-content/uploads/2016/03/71ZhQVuJIAL._SL1500_.jpg" alt="" width="268" height="178" /></td>
<td><img src="http://www.eddiecarbin.com/wp/wp-content/uploads/2017/02/71VbhjkOjZL._SX522_.jpg" alt="" width="200" height="200" /></td>
</tr>
</tbody>
</table>

Infrared Sensor

This would be good if you want to use a normal bike with an exercise stand. I will try to make a tutorial for using an infrared sensor in the future.  Please 
Visit Paul Yan site has great instruction on how to get the wheel rotation of the bike using an Infrared Sensor.

https://pauldyan.wordpress.com/2016/01/24/my-vr-bike/


***

Microcontroller

We suggest that you use a board that has BLE onboard.  Adafruit sells a few boards that include Bluetooth. Feather board.

Support for the Arduino UNO 101 board is coming soon.

<p>Board setup CycleVR.<br /><a href="https://github.com/3lbsadmin/CycleVR/wiki/Adafruit-Feather-board">Adafruit Feather 32u4 board</a><br /><a href="https://github.com/3lbsadmin/CycleVR/wiki/Arduino-101">Arduino 101 board</a></p>
