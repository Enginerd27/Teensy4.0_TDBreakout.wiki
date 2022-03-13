Welcome to the Teensy4.0_TDBreakout wiki! 

This is a draft of assembly instructions for Tall Dog Electronics breakout board for the Teensy 4.0

I purchased the Teensy 4.0 Breakout (Rev A, Standard) with switches for a Teensy 4.0 that I already had, and had male header rails attached. I also had a Teensy 3.5 and the accompanying [Teensy 3.5 Breakout from Tall Dog](https://d3s5r33r268y59.cloudfront.net/datasheets/8410/2017-01-23-08-58-32/Teensy_3.5_3.6_Breakout_Revision_A_Standard_Datasheet.pdf) to reference. These instructions break out from and refer to the [Tall Dog datasheet](https://d3s5r33r268y59.cloudfront.net/datasheets/19936/2020-05-01-05-55-00/Teensy_4.0_Breakout_Revision_A_Datasheet.pdf).

Assembly Instructions:

# Preparing the Teensy

1. On the Teensy 4.0, cut the trace where indicated to separate Vin from VUSB.

<p align="center">
  <img width="500" src="https://github.com/Enginerd27/Teensy4.0_TDBreakout/blob/main/Readme%20Images/Illustration%201%20VinVusb.png">
</p>

2. The first item to install on the Teensy is the flex cable (part B). Hand soldering this cable on the board can be tricky, so it is best to have as few components in the way as possible. Using solder paste instead of wire solder may be helpful - your mileage may vary. The illustration is from [preliminary design work posted on the PRJC forum](https://forum.pjrc.com/threads/57122-Teensy-4-0-Breakout-Kit?p=211992&viewfull=1#post211992).

<p align="center">
  <img src="https://forum.pjrc.com/attachment.php?attachmentid=17158&d=1565416424&thumb=1" width="500" title="Flex cable orientation on Teensy 4.0">
</p>

3. Locate the 2x5 SMD male header (part D). 
    1. Use a razor knife or sandpaper to remove any plastic on the ends that might interfere with the header fitting well between the two side rails of the Teensy. 
    2. Place the Teensy so the bottom side is facing up. Apply flux onto the 2 rows of 5 rectangular pads (10 in total) marked 24 through 33. 
    3. Place the 2×5 SMD male header (part D) onto the pads and solder it in place. You can secure the header using tape or a small drop of glue. The alignment doesn't have to be too perfect, just get it as close as you can. Be sparing with your solder to avoid bridging the test connections between the pads.

<p align="center">
  <img src="https://github.com/Enginerd27/Teensy4.0_TDBreakout/blob/main/Readme%20Images/10%20pin%20header%20location.png" width="400" title=" 10 pin SMD Header Location on Teensy 4.0">
</p>

4. (omit if Teensy already has male header pins installed) Snap or cut two 14-pin lengths of through-hole male header (from part C). Position them along the two longer edges on the underside of the Teensy. You won’t be able to use a breadboard to align these headers, so tack them in place or use spare female header strips to rig a fixture before fully soldering them.

5. Snap off a 5-pin length of through-hole male header (from part C). There is no corresponding connection on the breakout board for the 3.3V or GND pins. You may choose to remove these header pins or leave them and modify the female header on the breakout board. Place the header so that it interfaces with the ON/OFF, PROGRAM, GND, 3.3V, and VBAT pins along the underside of the Teensy. Solder the header in place. You can use a female header strip to keep the pins aligned while soldering.

6. There is an isolated pad on the Teensy for VUSB located next to the flex cable. Snap off a single male pin header, and using a female header strip for alignment, solder the pin in place.

<p align="center">
  <img src="https://github.com/Enginerd27/Teensy4.0_TDBreakout/blob/main/Readme%20Images/VUSB%20pad.png" width="400" title="Rando VUSB pad">
</p>

# Assembling the Breakout Board

1. If the Teensy Breakout PCB (part A) has carrier rails (REV-A2 or later), decide whether you want to leave them in place or remove them. Otherwise, skip this step.

     1. If you leave the carrier rails in place, you can jump whichever signals you want out onto the rails. You can also cut any of the exposed traces connecting the holes on the underside of the board. The mounting holes at either end of the rails are designed for #2 machine screws (part H) but M2 screws work too. The v-scoring is pretty strong, but you can further strengthen the perforated area with a thin line of epoxy.

     2. If you remove the carrier rails (for typical breadboard use), apply pressure to one rail until you feel the material in the perforated area (v-score) begin to break. Using a pair of flat-head pliers makes this easier. Apply pressure in the opposite direction. Work the joint back and forth until it separates, then do the same for the other rail. You can sand or file down any rough edges. Snap off and put aside two 28-pin through-hole male header strips (part C) to use later (in step ***todo fillin step reference***).

2. Choose one of the following:

    1. Place and solder a slide switch (part F) into the three holes outlined with a rectangle and marked VIN-VUSB on the breakout board. You can also install the second slide switch into the similar location marked HST-DEV.

    2. You can use a 3-pin length of male header (from part C) and a jumper (part H) in place of either switch for a more permanent method of configuring these signals.

<p align="center">
  <img src="https://github.com/Enginerd27/Teensy4.0_TDBreakout/blob/main/Readme%20Images/Illustration%202%20SwitchLocation.png" width="500" title="Hilight of switch mounting locations on Teensy 4.0 Breakout Board">
</p>

3. If you're going to use the RTC battery holder on the breakout board,  it is best to install it next. If installed after the Teensy sockets, the pins and any excess solder may interfere with the battery holder mounting flush to the board. Observe the orientation of the battery holder, flux, and solder the two pads in place.

4. Test fit your female headers on the breakout board. 
    1. You can try inserting all of the male pins into the sockets, and then testing to see if all the pins on the sockets line up with the breakout board holes. If anything doesn't fit well, sand or shave the plastic, or bend gently to adjust.
    2. The SMD headers on the Teensy are slightly higher than the rest of the pins - this is normal. Tack the corners of the main teensy sockets to the breakout board, minding the alignment of the sockets to the board as you go.
