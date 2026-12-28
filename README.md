My project is a 10 stage coilgun or electromagnetic accelerator. 
It is arduino-controlled, and it works as following: power from a bench supply (batteries if you'd like) is fed to a voltage booster which bring it up to about 300 volts.
That voltage is then fed to all the stages' capacitor. There is a main positive and negative line on either side of the row of stages, and a diode stops the energy from one capacitor going back into the main line and through another stage. 
Then, between each capacitor's legs, there are these three things: a coil of about 300 turns of 22AWG enameled copper wire, a flyback diode in parallel to the coil, and an IGBT. 
The coil is connected to the - of the diode making sure the voltage only goes from the main line to stages, and not the opposite, and the + of the IGBT. Same for the flyback diode, wired in reverse. 
Then the - of the IGBT is connected to the main ground line. The gate of the IGBT is connected to the output of a gate driver, which is given about 16 volts from 2 2S lipos in series and is controlled by an arduino nano. 
And there you have it, that's it. (oh also the 'barrel' is a 50cm polycarbonate tube. clear, so easy to work with, and both strong and slightly bendable so it doesn't snap unless you want it to). 

The "COILGUN - Improved stage" file is for the stages, this holds the components in the stage in place. You also have the "Coil holder" file for, well, holding the wounded wire in place. Then there is the barrel holder ("Barrel stand"), so all of that makes it easier. 

I have also implemented the code for the Arduino I am using. Note that of course, if you are using any different microcontroller other than Arduino, this will have to be adapted. For now I have an IR sensor for helping me determine the optimal time of activation for each stage. I have not done this past the second stage yet. 

The file named "Coilgun-new.zip" is a ready for production PCB design for all the 10 gate drivers, all supplied by the same voltage and ground, so that for each there is a free hole for the input from the arduino and an output for the IGBTs. (dupont cables can do that for you). Here is what it looks like: 
<img width="550" height="124" alt="Screenshot 2026-12-28 at 5 01 19 PM" src="https://github.com/user-attachments/assets/44739f43-0c9a-43d3-94e2-1ef3c2183240" />

Here is a picture of my current setup:
<img width="2682" height="1788" alt="Photo on 12-23-26 at 12 16 AM #2" src="https://github.com/user-attachments/assets/483bf60f-7f81-4817-ac60-0b1185e26ebc" />
