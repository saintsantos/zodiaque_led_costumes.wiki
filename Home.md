# Zodiaque LED Costumes Wiki

### This is the wiki that will explain the basic functionality of the code in this repo and how it can be used and modified for future functionality.

We have two major stages of this repo in the history:

Twinkle-pulse code:
https://www.youtube.com/watch?v=1P5vAqy7N7s

Twinkle-audio code:
https://www.youtube.com/watch?v=5MNX-B2d-Jg

Choosing each one of these repos will change the way the LEDs will react to movement. The top video's codebase will make a pulsing effect while the dancer is moving, and a twinkle effect when the dancer is still. The bottom video's codebase will make the LEDs reactive to audio when the dancer is moving, and twinkle when the dancer is still.

The top code is on the branch `pulse_trans`. To check it out use the drop down in the upper left corner of this repo and choose that branch. This will twinkle when the dancer is not moving and will pulse alternate LEDs on and off when the dancer is moving.

The bottom code is on the branch `showtime`. This code was used in the performance. It will twinkle when the dancers are not moving and make the LEDs react to sound when the dancers are moving.

Both of these branches are completely ready-to-go and can simply be downloaded and loaded onto a circuit playground and run using a strip of any length. Simply edit the `NUM_PIXELS` variable defined at the top of the file in order to choose the number of LEDs we want to run this code on. While this code was only designed to work on a strip of LEDs 12 pixels in length, it should work on strips with any number of LEDs.

There is also code for interrupts for a different costume referenced at: https://gist.github.com/saintsantos/539919fc306ea942fdb33512d6e96f42

This handles a wireless DMX interrupt to the circuit playground and uses that as a method of moving an animation forward. I have pulled out only the section of the code that I wrote and inserted that into the gist snippet linked above. 