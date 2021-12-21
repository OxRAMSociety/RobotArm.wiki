
**[RAMPS 1.4]** is an *Arduino MEGA 2560* shield commonly used for 3D printers.
It supports *5 stepper motors*, endstops, multiple fans, a heated bed and *a monitor*. 

It operates at **12V**, and has two pairs of connectors for power (one at 11A and one at **5A**).
We won't need the former, since this is only powering the heated bed.

The schematics for the board is the following.

![Schematics for RAMPS 1.4](https://reprap.org/mediawiki/images/f/f6/RAMPS1.4schematic.png)

To control the stepper motors, some of the analog pins are used [as digital].
As such most examples will use the "digital notation" (e.g., `56` instead of `A2`) and in general any pin number higher than `53` corresponds to analog pin `A(54-pin)`.

A snippet of code with all pins defined can be found [here][pin-layout].

# Endstops

We don't really need endstops for the robot arm, but let's keep in mind that we have access to them (for example as safety stop?).

The most common type of [mechanical endstops] is the *Normally Closed* and show a `LOW` read when triggered.
Depending on the type of endstop you might want to use Arduino's internal *pull-up resistors* by setting pin mode to `INPUT_PULLUP`.

Something like this should work

```{#endstops .c}
#define ENDSTOP_X_MIN 3

setup() {
    // ...
    pinMode(ENDSTOP_X_MIN, INPUT)
    // ...
}

loop() {
    // ...
    if (digitalRead(ENDSTOP_X_MIN) == LOW) {
        // do stuff when endstop is triggered
    }
    // ...
}
```

# Drivers

We will be able to controll 5 out of 6 stepper motors from the RAMPS 1.4.
For other ways to extend the board see the [following section](#extending-the-board).

See the [drivers section] in the RepRap page for driver compatibility information.

Before connecting the driver, you should set up the jumpers to define the microsteps for each particular driver.
Experiment with this to see what works best for our setup.

The *trimpod* on the drivers can be used to limit the maximum current provided to the stepper motor.
If the stepper motor gets hot easily, consider turning down (counter clockwise) the max current.

# Motors

We need different NEMA motors for the arm, but the this shouldn't make any huge difference in the connections with the board.

Motor connectors can be *straight* or *crossed* (check for continuity to figure out what you have, if necessary).

![Motors wiring](https://reprap.org/mediawiki/images/f/f6/Rampsv14_wiring_motor_coils.png)

The connection goes in only one way on the motor side.
On the board side, as far as I can tell, connecting the cable in one way or another will only affect the direction of rotation.

# Power supply

We only need to connect the pair of cables marked as **5A** to a power supply able to sustain **12V** (and provide *at least* 5A of current).

> **Note:** a power supply that provide more amperage (e.g., 30A) is fine, while we shouldn't run more than 12V through the system (the RAMPS is able to handle 24V but the Arduino Mega is not).

The Arduino MEGA is powered through the RAMPS board if the `D1` diode is present, otherwise you will need to power it separately (allowing for more voltage to be supplied to the RAMPS shield).

![How to locate the D1 diode on the board](https://reprap.org/mediawiki/images/thumb/e/e0/D1D2.jpg/784px-D1D2.jpg)

You can find many videos on YouTube on how to setup a power supply.
Here is one [good example][power-supply-video].

You will need some cables (e.g., the cables to connect a laptop charger to the AC socket) and a screwdriver to finetune the output voltage.

Remember to adjuct the voltage provided by the power supply before connecting it to the system.

# Extending the board

In order to connect a 6th stepper motor to the RAMPS 1.4 we use a generic stepper motor extender like the one shown in the picture below.
For different ways of extending the RAMPS board with additional stepper motors see [this][additional-motors].

<p align="center">
<img src="images/extender.jpg">
</p>

The stepper motor extender needs to be connected to the 12V power supply and will connect the stepper motor to the RAMPS 1.4.

To connect the extender to the RAMPS, we need to connect 5V and ground pins along with *enable*, *direction*, and *step* pins.
In our case we are using the AUX-2 cluster in the RAMPS board which provides multiple 5V and ground pins along with `D40`, `D42` and `D44` unused pins (see [build log] for more details).

We can then setup the additional motor in the Arduino code like this:

```{#additional-motor .c}
#define A_STEP_PIN         42
#define A_DIR_PIN          40
#define A_ENABLE_PIN       44
```

In this particular extension board, the microsteps for the motor driver can be configured with a DIP switch (instead of the jumpers used in the RAMPS board).

# LCD Display

The RAMPS 1.4 board is compatible with a standard 128x64 LCD display.
RAMPS kits for DIY 3D printers usually provide a [graphic smart controller][lcd-display] similar to the one shown below.

<p align="center">
<img src="images/lcd-display.jpg">
</p>

The LCD supports a 4bit serial display interface and is compatible with the [u8g2] Arduino library.

According to the pinout

![Adapter pinout](https://reprap.org/mediawiki/images/a/a6/Reprap_fgdc_smart_adapter_pinout.png)

the LCD display can be initialised as follows:

```{#lcd .c}
#include <SPI.h>
#include <U8g2lib.h>

// ...

#define LCD_CS 16
#define LCD_MOSI 17
#define LCD_SCK 23

// ...

U8G2_ST7920_128X64_1_SW_SPI u8g2(U8G2_R0, LCD_SCK, LCD_MOSI, LCD_CS);
```

Have a look at the [example setup code][lcd-display-example] and at the [wiki][u8g2-wiki] for more information on how to use the LCD display.

# Troubleshooting

You can find some tips on how to troubleshoot the RAMPS shield [here][troubleshooting].

<!-- Resources -->

[RAMPS 1.4]: https://reprap.org/wiki/RAMPS_1.4
[as digital]: https://forum.arduino.cc/t/configure-genuino-mega-2560-analog-pins-to-digital-i-o/395626/2
[mechanical endstops]: https://reprap.org/wiki/Mechanical_Endstop
[drivers section]: https://reprap.org/wiki/RAMPS_1.4#Drivers
[power-supply-video]: https://www.youtube.com/watch?v=Ls-6BeLHbA0
[pin-layout]: https://reprap.org/wiki/RAMPS_1.4#Pins
[troubleshooting]: https://reprap.org/mediawiki/index.php?title=Arduino_Mega_Pololu_Shield#Stepper_Driver_Testing
[additional-motors]: https://reprap.org/wiki/Adding_more_extruders
[build-log]: Hardware-build-log.md
[lcd-display]: https://reprap.org/wiki/RepRapDiscount_Full_Graphic_Smart_Controller
[u8g2]: https://github.com/olikraus/u8g2
[u8g2-wiki]: https://github.com/olikraus/u8g2/wiki
[lcd-display-example]: https://github.com/OxRAMSociety/RobotArm/blob/main/Electronics/setup-tests/lcd-display/lcd-display.ino
