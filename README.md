# Emergency locator transmitter

Firmware for a Cypress PSoC 5LP that turns a typed or received message into Morse code and signals it with sound, light and semaphore flags.

## What it does

- Reads a 3x4 matrix keypad: a digit key picks a prerecorded message (`1` is `SOS`), `*` sends it.
- Receives free-text messages over UART (interrupt-driven RX, newline-terminated) and sends them the same way.
- Translates the message to Morse code and shows it on the character LCD, scrolling messages longer than 16 characters.
- Plays each dot and dash as a sine tone through the DAC, paced by a hardware timer, and echoes the Morse string over UART TX.
- Reads a photoresistor through the ADC to decide between day and night: at night the four LEDs blink with the tones, by day two servos wave semaphore flags (up for dot, horizontal for dash, down for a pause).
- Push buttons: SW1 held plays a continuous tone with the LEDs on, SW2 and SW3 emit a short and a long signal, SW4 selects which servo follows the potentiometer.

## Hardware and stack

- Cypress PSoC 5LP, part CY8C5888LTI-LP097 (from the `.cyprj`).
- PSoC Creator 4.3 (workspace last saved with 4.3.0.1445), ARM GCC 5.4.1 toolchain.
- C.
- Components in the TopDesign: Character LCD (`LCD_Screen`), Delta-Sigma ADC behind an analog mux (potentiometer and photoresistor), VDAC8 (`VDAC`), Timer, two PWMs driving the servos, UART with an RX interrupt (`Rx_Int`), four LEDs (`Pin_D1..D4`), four push buttons (`Pin_SW1..SW4`), keypad GPIO (`COL1..COL3`, `ROW0..ROW3`).

## Build and flash

1. Open `PSoC 5LP.cywrk` in PSoC Creator 4.3 or later. The workspace holds two projects:
   - `FirstLab.cydsn`: the transmitter. All application code lives here (`main.c`, `keypad.c`, `translator.c`, `morse.c`, `printer.c`, `soundhandler.c`, `lightsensor.c`, `lighter.c`, `semaphores.c`).
   - `TestInterrupt.cydsn`: a small test that toggles an LED from a button interrupt. Not part of the transmitter.
2. With `FirstLab` as the active project, run Build. PSoC Creator regenerates `Generated_Source/` and the build output under `FirstLab.cydsn/`; they are not tracked.
3. Connect the board and run Program.

## Project context

- Digital electronics course, Université libre de Bruxelles (ULB), 2023.
- University team project, uploaded by one member.
- Archived; no further development.
