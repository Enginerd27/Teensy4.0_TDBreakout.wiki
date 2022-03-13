Welcome to the Teensy4.0_TDBreakout wiki! This is a draft of assembly instructions for Tall Dog Electronics breakout board for the Teensy 4.0

I purchased the Teensy 4.0 Breakout (Rev A, Standard) with switches for a Teensy 4.0 that I already had, and had male header rails attached. I also had a Teensy 3.5 and the accompanying Teensy 3.5 Breakout from Tall Dog to reference. These instructions break out from and refer to the Tall Dog datasheet.

Assembly Instructions:

1. On the Teensy 4.0, cut the trace where indicated to separate Vin from VUSB.

<p align="center">
  <img width="500" src="https://github.com/Enginerd27/Teensy4.0_TDBreakout/blob/main/Readme%20Images/Illustration%201%20VinVusb.png">
</p>

2. If the Teensy Breakout PCB (part A) has carrier rails (REV-A2 or later), decide whether you want to leave them in place or remove them. Otherwise, skip this step.

     1. If you leave the carrier rails in place, you can jump whichever signals you want out onto the rails. You can also cut any of the exposed traces connecting the holes on the underside of the board. The mounting holes at either end of the rails are designed for #2 machine screws (part H) but M2 screws work too. The v-scoring is pretty strong, but you can further strengthen the perforated area with a thin line of epoxy.

     2. If you remove the carrier rails (for typical breadboard use), apply pressure to one rail until you feel the material in the perforated area (v-score) begin to break. Using a pair of flat-head pliers makes this easier. Apply pressure in the opposite direction. Work the joint back and forth until it separates, then do the same for the other rail. You can sand or file down any rough edges. Snap off and put aside two 28-pin through-hole male header strips (part C) to use later (in step ***todo fillin step reference***).

3. Choose one of the following:

    1. Place and solder a slide switch (part F) into the three holes outlined with a rectangle and marked VIN-VUSB on the breakout board. You can also install the second slide switch into the similar location marked HST-DEV.

    2. You can use a 3-pin length of male header (from part B) and a jumper (part H) in place of either switch for a more permanent method of configuring these signals.

<p align="center">
  <img src="https://github.com/Enginerd27/Teensy4.0_TDBreakout/blob/main/Readme%20Images/Illustration%202%20SwitchLocation.png" width="500" title="Hilight of switch mounting locations on Teensy 4.0 Breakout Board">
</p>



