Oh boy, here comes the hard part. For the electronics, you'll need 4 piezo sensors, an Leonardo Arduino/Arduino Micro (or knockoff), and cable to connect Arduino to computer (whatever your Arduino and computer uses, typically micro-usb to usb a). 
> If your tech savy, you can also get a numpad and figure that out yourself for extra input buttons.

Now depending on how you're doing this, this can be pretty easy or pretty hard.

Essentially, all you need to do is connect the piezo sensors to A0-A3 (one wire from each piezo to one pin on the Arduino) and the other wire from each piezo sensor to the 3.3v. So you could just tape the wires together, or if they have proper connections, just plug them in. 

The issue I had is that the piezo sensors were a bit short, so I bought a set of dupont wires, cut one end off, and the soldered them to the piezos to extend their length. 

Additionally, I cut 4 females, and soldered them all together to a male, so that way I could just plug in each piezo sensor to this wacky 1-to-4 wire connected to the ground:

![Piezo Sensors](https://github.com/MoshirMoshir/DIY-TaTaCon/blob/main/images/Piezo_Sensors.jpg)
![Cut females](https://github.com/MoshirMoshir/DIY-TaTaCon/blob/main/images/Stripping.jpg)
![1-to-4](https://github.com/MoshirMoshir/DIY-TaTaCon/blob/main/images/Split.jpg)

---

By the end of all the wiring, it should look something like this:
![Finished wiring](https://github.com/MoshirMoshir/DIY-TaTaCon/blob/main/images/Arduino_Back.jpg)

---

Alternatively, instead of wiring things directly to the Arduino, you could get the dupont wires and connect everything with a breadboard. This could be easier, as you would mostly just plug things into the bread board, no soldering needed, but you'll need to learn how a breadboard works, as I don't have any pictures at the moment.

```<<<``` [Step 3](https://github.com/MoshirMoshir/DIY-TaTaCon/wiki/Step-3-%E2%80%90-Drilling-Holes) | [Step 5](https://github.com/MoshirMoshir/DIY-TaTaCon/wiki/Step-5-%E2%80%90-Putting-Everything-Together) ```>>>```