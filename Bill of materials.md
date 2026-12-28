Below is two categories; one for the components in each stage, and another for the components that don't stack with the number of stages you add. 

General components:
- Arduino nano (any microcontroller works) 
~10-20$
- Bench power supply (easier to work with but batteries should work fine also I guess)
~20-80$
- Voltage booster (just a generic voltage booster that puts the voltage to around 300 volts)
~15$
- Polycarbonate tube 'barrel'. 9mm inner diameter and 11mm outer diameter. (I thought 50cm was a sensible length for this project, but if you plan on making more/less stages, change it how you will. Give about 5cm per stage I'd say).
~10$
- 8mm iron bar. I had a saw at home so I was able to cut it down for a suitable projectile length of about 3cm, but if you do not own a saw, then that's kind of a skill issue I guess. (just kidding either get a cheap hacksaw like I did, surely you can find one for under 10 bucks, or find someplace you can order small pieces of iron like that).
- I use 2S LIPOs for powering the gate drivers, as the IGBTs like having around 15V on their gates. I used these because they were lying around, but any battery works. I dunno if the bench supply would work though, as you need power to rise and fall pretty quickly, but maybe it could also work, I just don't know. \
- A bunch of dupont wires, and maybe a breadboard or a PCB for the gate drivers.
- An IR sensor if you'd like to experiment yourself with determining the optimal activation timings of each stage. I have not done this past the second stage yet, and also I am sure it will differ due to many things in that it is possible your optimal activation times will not be the same as mine. 

1 per stage:
- A coil (I recommend buying a big coil of 22AWG enameled copper wire and then making the coils yourself. I believe that comes out to be cheaper. The coils are about 300-350 turns with starting diameter about 12mm)
~30$ for one pound
- A capacitor, I have 400V 150uF ones, but if you want bigger ones go for it. 
~10$ for 5-10 of them
- A flyback diode (I have the RHR30120, but they may be hard to find as they are discontined/obsolete ones. Find some that won't fail you, at least 300 amps of peak surge current and a bunch more voltage than what you are dealing with, to be safe)
~10$ for 5
- An IGBT (I am using the NGTB50N65FL2WG, but I would maybe recommend getting better/higher rated ones if you want to be sure they won't ever fail)
~15$ for 5-10
- A small diode so that the stage never gives current back to the main power line and only takes from it. I was using also the RHR30120, and then I realized that was a bit of a waste so I am waiting for the 1N4007 to arrive. They are rated for 1000 volts, and 1 amp way enough for that purpose. Also in the stage file, it is designed to have the RHR30120 to be the one doing that job, so yeah. 
~2-5$ for 20-100
- And a gate driver, specifically the TC4420CPA, although I am sure many others are suited for this purpose. If you are to get different parts, make sure this matches the voltage for your IGBT.
- Pull-down resistor. These are optional, but I do recommend them. They are to avoid your gate driver giving confusing information to your IGBT, making you stages potentially leak current, and not respond to commands. Pretty much anything works, I had spare 100k ohm resistors lying around, but I think anything above some 10k ohms works, because otherwise you might be letting too much current through and your microcontroller maybe will not be able to give enough current to trigger the gate drivers, and then you got another problem that will take hours to find. (maybe). (wire them between each input and ground of the gate drivers). 


And that's it!
*** my prices are given by my memory of buying them on aliexpress. If I remembered incorrectly or if you are getting the components elsewhere the prices may vary (a lot). 
