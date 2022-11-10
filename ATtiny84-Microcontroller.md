### Pinout

(Arduino pin numbers in parentheses)
```
ATtiny84 ----------------
                          _____
            VCC  (  ) 01-|°    |-14 (  ) GND
Jmp: Use Speaker (10) 02-|     |-13 (00) ENABLE (MiniDin 7)
     Speaker (+) (09) 03-|     |-12 (01) D3: Run, Left (MiniDin 5)
            N.C. (11) 04-|     |-11 (02) D2: Select, Down (MiniDin 4)
             LED (08) 05-|     |-10 (03) D1: II, Right (MiniDin 3)
            N.C. (07) 06-|     |-09 (04) SELECT (MiniDin 6)
          /RESET (06) 07-|_____|-08 (05) D0: I, Up (MiniDin 2)

| Fuses: 
| -----------
| low:   0xE2
| high:  0xD7
| ext.:  0xFF
| lock:  0xFF
```
--- 

### Programming
Use your favorite programmer to burn the provided HEX file to the IC. If you have no clue how to do that research these:
* Programming ATtiny84 with Arduino as ISP
* XGecu TL866II
* Programming ATtiny84 usbasp

---

### Source Code
The source code is available in the repository. Open it in the `Arduino IDE` and change it to your needs.

You may want to install the `megaTinyCore` from the `board manager`.