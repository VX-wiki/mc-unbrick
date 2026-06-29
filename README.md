==============================================================
  VECTRIX MOTOR CONTROLLER - UNBRICK / REFLASH KIT
  (TMS320F241 / F243 DSP, programmed through the JTAG header)
==============================================================

This kit reflashes a dead / bricked Vectrix motor controller (MC)
through its JTAG port, using an old Spectrum Digital XDS510-style
emulator and TI's free "prg2xx" flashing program. No Code Composer
Studio and no license needed.

The firmware in this kit is a RECOVERY FIRMWARE based on ancient,
publicly-available MC firmware. After flashing, the controller reports
its version over CAN as:

        UNBRK-26

That is how you confirm this build is on the unit.


--------------------------------------------------------------
 DISCLAIMER - PLEASE READ
--------------------------------------------------------------
 - This is EXPERIMENTAL and done entirely AT YOUR OWN RISK. You can
   permanently damage the controller, the emulator, or your PC. There is
   NO warranty of any kind, express or implied. If you are not
   comfortable with these steps, do NOT proceed - get someone who is.
 - This uses OLD software on OLD hardware (Windows XP, parallel ports,
   obsolete tools). If you are not technically inclined, ASK FOR HELP
   from someone who knows what they are doing and is generally good
   around computers - ESPECIALLY old ones. This is not a beginner
   project, and old PCs / emulators have plenty of quirks.
 - This package was made WITHOUT any reverse-engineering of licensed or
   proprietary code. It uses only Texas Instruments' publicly-available
   flash tools and flash algorithms, and publicly-available motor-
   controller firmware. Use it responsibly and at your own discretion.


--------------------------------------------------------------
 BEFORE YOU START
--------------------------------------------------------------
 - This needs basic electronics skill: a high voltage bench power supply 
   or a battery power source, careful wiring, no shorts. If that is not you, 
   get someone who can help.
 - High voltage is dangerous and can kill you. Use every possible precaution
   you can, life is precious, cherish it.	
 - The MC must be POWERED while flashing (the DSP has to be alive).
 - The ORDER of steps matters. Follow them exactly.


--------------------------------------------------------------
 WHAT IS IN THIS FOLDER
--------------------------------------------------------------
   Setupprg2xx.exe   - installer for the flashing program (run first)
   prg2xxw.txt       - reference manual for the flashing program
   hex_to_out.py     - (optional) builds a new firmware file; needs Python
   f243\             - flash algorithms + the firmware + the flash script
        FLASH-UNBRK.bat       - the one-click flashing script
        recovery-unbrk26.out  - the recovery firmware (flashed by default)
        (everything else)     - leave it alone


--------------------------------------------------------------
 WHAT YOU NEED TO BUY
--------------------------------------------------------------
 You need a JTAG "emulator" (the box between PC and MC), a cable, and a
 power supply. Two ways to go:

 OPTION A - the proven way (what this kit is set up for)
   * A PARALLEL-PORT emulator: XDS510PP, XDS510PP+, or SPI515.
       eBay, about $50-150. Old, but they work with prg2xx.
   * A PC with a REAL parallel (LPT) port, running Windows XP.
       USB-to-parallel adapters DO NOT work. An old XP PC, or a PCIe
       parallel card in one, is fine.
   * A 14-pin TI JTAG cable (2x7, 2.54mm) to reach the MC's header.
       AliExpress: search "TI 14 pin JTAG cable".
   * A bench power supply (about 12V, current limit ~1A) for the MC.

 OPTION B - USB emulator (modern PC, but DIFFERENT software)
   prg2xx only works with parallel emulators. With a USB one you must
   use "SDFlash" (free) or Code Composer Studio 3.3 instead. The same
   firmware file here still works.
   USB emulators that WORK with this chip:
     * Spectrum Digital XDS510 USB / USB Plus   (best USB choice)
     * A real "XDS510 USB" clone from AliExpress ($25-50) - ONLY if it
       says XDS510 and lists CCS 3.3 / C2000 support.
     * Blackhawk USB510 / USB560
     * Signum JTAGjet (comes with its own flashing tool)

   *** DO NOT BUY an "XDS100" (v1/v2/v3). It is the cheapest and most
       common one on AliExpress, but it CANNOT program this chip.
       Also avoid "XDS200". ***


--------------------------------------------------------------
 INSTALL (once, on the Windows XP PC)
--------------------------------------------------------------
 1. Run Setupprg2xx.exe. Accept the default folder:  C:\specdig\prg2xx
 2. Copy the "f243" folder from this kit into:        C:\specdig\prg2xx\f243
 3. Plug the emulator into the PC's parallel port AND into the MC's
    14-pin JTAG header (it is keyed - pin 6 is blocked).
 4. Power and wire up the MC - see the next section.


--------------------------------------------------------------
 POWERING & CONNECTING THE MC ON A BENCH
--------------------------------------------------------------
 The MC has a white multi-pin signal connector (see the photos that come
 with this kit). The pins you care about:

     CAN_H  - top-right            KEY-  - top row, 2nd column
     CAN_L  - middle-right         KEY+  - bottom-right

 1. Power the MC with minimum of about 100V (and ground) the usual way for bench work.
    You can also power it from 12V DCDC output with 12V (not tested but must work).

 2. TURN THE MC ON. The controller stays OFF until the keyswitch is
    closed. JUMPER the two keyswitch pins together - KEY+ and KEY- -
    with a short wire. (Same as turning the ignition key on.)

 3. CONNECT THE CAN BUS (needed to talk to the MC on a bench):
        PCAN  CAN_H  ->  MC  CAN_H
        PCAN  CAN_L  ->  MC  CAN_L
    Run the bus at 250 kbit/s. Keep the two CAN wires short and twisted.


--------------------------------------------------------------
 PARALLEL PORT SETUP (this is what usually causes trouble)
--------------------------------------------------------------
 1. In the PC BIOS, set the parallel port to EPP mode (or ECP).
    Plain "Standard / SPP" will NOT work.
 2. Find the port address (usually 378). Windows: Device Manager >
    Ports (LPT) > your port > Resources. The "-p 378" in the flash
    script must match that number.
 3. TEST the connection first (this does NOT change the chip):
        spi515.exe -x -n c2xx -f board.dat -v
    (use portio.exe instead of spi515.exe for a plain XDS510PP)
    If it reads the processor and passes -> you are ready to flash.
    If it errors, the file SdEmuLog.txt shows the settings it used.
 4. If you get reset / memory errors: open sdopts.cfg (in the Windows
    system folder) and RAISE "EmuPortSpeed" (bigger number = slower).
    Also make sure "EmuProductName" matches your emulator:
    XDS510PP, SPI515, or XDS510PP_PLUS.

 (USB users: your software has its own setup tool called SDConfig.
  Run SDConfig first - it sets up and tests the emulator before SDFlash.)


--------------------------------------------------------------
 FLASH THE CONTROLLER
--------------------------------------------------------------
 From  C:\specdig\prg2xx\f243 , just run:

        FLASH-UNBRK.bat

 It does three steps and pauses after each so you can check for errors:
   1. CLEAR   (set all flash bits to 0)
   2. ERASE   (set all flash bits to 1)
   3. PROGRAM + VERIFY  (write the recovery firmware and check it)

 *** IMPORTANT: always CLEAR then ERASE before PROGRAM. Writing firmware
     onto flash that was not erased first corrupts it and the unit goes
     dead silent. The script does this for you - do NOT skip steps. ***

 When all three say "Finished" with no ERROR:
   - Disconnect the emulator.
   - Power-cycle the MC (and re-jumper the keyswitch).
   - Connect the Vectrix diagnostic over CAN (250 kbit/s).
   - The version should read  UNBRK-26  -> it worked.


--------------------------------------------------------------
 IF SOMETHING GOES WRONG
--------------------------------------------------------------
   ERROR 111        - the firmware file is bad / corrupt.
   ERROR 113 / 109  - clock not right, or flash was not erased first.
   ERROR 114        - over-erased. Run BFLW0.BAT, then redo CLEAR + ERASE.
   PC hangs         - wrong "-p" number, no power on the MC, or reset held.

   DO NOT run BTEST.BAT after flashing - it writes junk at the start of
   flash and ruins the firmware.


--------------------------------------------------------------
 (OPTIONAL) MAKE YOUR OWN FIRMWARE FILE
--------------------------------------------------------------
 prg2xx needs a ".out" file. To turn a "$Axxxx" firmware text file into
 one, on any PC with Python 3:

        python hex_to_out.py  yourfirmware.hex  yourfirmware.out

 Put the result in the f243 folder and change the "set IMAGE=" line at
 the top of FLASH-UNBRK.bat to point at it.


--------------------------------------------------------------
 ABOUT THE CHIP (quick facts)
--------------------------------------------------------------
   - DSP: TMS320F241 (5V), 8K-word flash, no read protection.
   - Needs a 20 MHz internal clock and +5V on the VCCP pin to program.
   - The board has a standard TI 14-pin JTAG header - plug straight in,
     no soldering to the chip pins.
==============================================================
