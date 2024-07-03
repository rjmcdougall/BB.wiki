Goal: To share and document how to join the Burnerboard software development community and make a test board.  
Author: Ed with much help from Dan And Proto

Hardware:

Hardware: 
Necessary pieces:
Nano Pi  
https://www.friendlyelec.com/index.php?route=product/product&product_id=275
eMMC module 16GB (8GB won’t work)  https://www.amazon.com/gp/product/B07JHNZZXG/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1
Heat sink
https://www.amazon.com/gp/product/B07J9ZB8MM/ref=ppx_yo_dt_b_asin_title_o00_s01?ie=UTF8&psc=1
LED board (get this from Richard because he has several extras)

Sabrent 5V 4A power adapter
https://www.amazon.com/gp/product/B00MRGKPH8/ref=ppx_yo_dt_b_asin_title_o00_s06?ie=UTF8&psc=1
Teensy 3.6 (must be this one) with pins
https://www.sparkfun.com/products/14057
SmartLED Shield for Teensy.  For connecting teensy to panel: 
https://www.sparkfun.com/products/15046
http://docs.pixelmatix.com/SmartMatrix/
MicroSD card (>= 16GB)

Snip the end of the cable of the Sabrent power supply; split strip the ends of wires and solder them to the pads of the board.  Make sure that you correctly line up the polarity i.e. which is VCC and which is ground.  To do so you should use a multimeter on the bare ends.  Reversing this can fry your panel, so I recommend you check twice and label one of the wires.  
Insert the Teensy into the shield, and then into the panel.  Since this is a tester it likely does not need soldering. 

Assemble the Nano Pi to the heat sink shield (using the special heat conductive tape on the cpu), add eMMC, included antennas and cover.  
Connect the USB-C cable to power the Nano Pi and make sure it is getting 5V DC power.  Many computer chargers will try to give it 9V or higher voltage possibly causing damage.  The wall transformer needs to be rated higher than 1A because the Nano Pi uses higher amps, otherwise the Nano Pi will begin to boot but then reboot continuously.  I have found a 5V, 2.1A output such as an old iPad charger works fine.  
Optionally, connect a speaker (or headphones) to the teensy or a feather gps board.  
Prepare and insert the MicroSD card
Software:
Optional for devs:
Download and install Android Studio, currently 4.0.1. 
Get access to the BB repo from an admin (Richard)
To get an image reach out to Ed who can add you to this image (or Richard or Dan) or give you his microSd.  Use Balena etcher app to image a 16G or larger microSd. With the image. 
Eject the sd from your computer and insert it into the nanopi. Power up the nano pie and it will automatically transfer the image onto the EMMC card and you are done. If you want you can connect a monitor to hdmi and watch it go. Then turn off the power, remove the SD card, and then re-power. It should start coming up like a board. If you have a monitor plugged in it will look like when you ADP connect and use Vizor. The important step is that you do not want to boot up the nano pie with the SD card in there. It is only for installation as it will re-image the EMMC card every time you boot. Put the Sd card in storage for next time or use it for something else. 

Todo. Add board to Firebase (currently requires Dan or Richard). 
Then you can bring the board up and your Burnerboard app should see your new Dev board. 



Make sure you can connect with the [adb tool](https://developer.android.com/studio/command-line/adb).  You may need to [add platform-tools to your path](https://stackoverflow.com/questions/7609270/not-able-to-access-adb-in-os-x-through-terminal-command-not-found). If you plan to use wifi, be sure to set it up.  
If you need to verify what is happening, you can use the HDMI to connect a monitor and the usb ports to connect a mouse and keyboard.  

Open the project in Android Studio. 

Make or get an image.     Connect your MicroSD to your android dev and flash it with the latest apk. Then remove it and insert it into the nano pi. 

X G How wide is Pegasus? How long is Pegasus?
X St WiFi at plug. 
X St What is the voltage at the circuit? 12.13
O What does the square wave look like at the first LED strip’s end? Voltage and shape. 
X G Get 3wires to connect to end, scope, jumper wire

Voltage at source 12.13
Voltage at mid of top strip 12.04
Signal voltage at mid of top strip 4.

---------------