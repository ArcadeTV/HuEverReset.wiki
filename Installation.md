## PC Engine (japanese white model)

1. Separate the `POWER BOARD` from the `HuEverReset-PCB`. 

![HuEverReset pcb](https://github.com/ArcadeTV/HuEverReset/blob/main/HuEverReset_brd.png?raw=true)

2. If you want to use the `ISP Header` to programm the HEX file to the ATtiny84, solder only `IC1` to the HuEverReset-PCB and leave the rest unpopulated. Otherwise use your trusty programmer to burn the firmware.
3. Populate the boards with all required parts.
4. Find the `EMI Filters` near the `Mini-DIN Socket` where your controller connects to the console.
5. There may be some excessive solder on the unpopulated middle pin of the filter - remove with some solder wick to ensure the pcb lies flat on the mainboard and the filter-pins are nicely sticking out the holes.

![HuEverReset pcb](https://github.com/ArcadeTV/HuEverReset/blob/main/HuEverReset_install_01.jpg?raw=true)

6. Insulate the ISP Header from the bottom side of the pcb with tape and solder the `HuEverReset-PCB` to the 14 pins. Take care they make a good connection.

![HuEverReset pcb](https://github.com/ArcadeTV/HuEverReset/blob/main/HuEverReset_brd_btm.png?raw=true)

7. If you want to use the `acoustic feedback feature`, close `J1` and connect the positive pin of your piezo speaker to the `SPK` pad. I recommend a 200-300 Ohms resistor between the speaker's positive pin and the pad to lower its volume a bit.  You can connect a switch that opens and closes `J1` if you want more control over this feature. Otherwise leave `J1` open to disable the beeping.
8. You may want to add a power LED to the console, but please don't go crazy and drill holes in your precious PC Engine. Instead tape and fill the existing cutouts with transparent hotglue and install your LED behind that.

![HuEverReset pcb](https://github.com/ArcadeTV/HuEverReset/blob/main/HuEverReset_install_led.jpg?raw=true)

9. Connect the `5V` and `GND` pads to appropriate points. Find them with your multimeter by checking for a connection between the 7805CV regulator's output-pin (5V) and middle-pin (GND), then prepare the `POWER BOARD` like this:

![HuEverReset pcb](https://github.com/ArcadeTV/HuEverReset/blob/main/HuEverReset_install_02.jpg?raw=true)

10. Replace the 7805CV regulator with your `POWER BOARD` and connect the pcbs with a wire. Both pcbs have a pad labled PSW for the connection.

---

If you did well, you can switch on your PC Engine and fire up a game via your `TURBO EVERDRIVE`. You don't have to stand up from the couch any more to get back into the menu to select a new game, just press and hold the magic button combo for 2 seconds:

`I`+`II`+`RUN`+`SELECT`

---

## Duo/R/RX/Core/SuperGrafx

The intial release of the pcb was intended for the classic white japanese PC Enging model, though technically the mod could be done on any PC Engine console. You will need to make sure the pins you are going to solder are correct for your DUO/R/RX, Core or Super Grafx. 

You need to know the pinout of the controller port and trace the lines to the EMI filters near it.

![Controller Port Pinout](https://github.com/ArcadeTV/HuEverReset/blob/main/pce_cntrl_port_blk.png?raw=true)

The pin numbers of the controller port match the numbers printed on the pcb where they make contact with the pins of the filters. Tab the connection as shown and wire to the pcb where the little arrows are printed.

```
Contr.Port   Filter     Console internals
    ˅          ˅               ˅
    |--------|-|-|------------->
                 ˄
              Tab here
```