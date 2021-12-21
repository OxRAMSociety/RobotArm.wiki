
1. Connect the power supply.

<p align="center" width="600">
<img src="images/building-log/power-supply.jpg">
</p>

2. Connect the RAMPS 1.4 board matching the colors of the cables.

<p align="center" width="600">
<img src="images/building-log/power-ramps.jpg">
</p>

3. Setup the jumpers and install the 5 drivers on the RAMPS 1.4. Since we are using *A4988* drivers, setting all the jumpers will set the micro stepping to 1/16 of a step.

<p align="center" width="600">
<img src="images/building-log/drivers.jpg">
<img src="images/building-log/drivers2.jpg">
</p>

4. Connect the motors.

<p align="center" width="600">
<img src="images/building-log/motors.jpg">
</p>

5. Connect the stepper motor extender directly to the power supply matching the colors of the cables and install the driver.

<p align="center" width="600">
<img src="images/building-log/extender.jpg">
</p>

6. Connect the extender to the main RAMPS board.

We need 5 cables: 2 for 5V and ground (here red and black respectively) and 3 for the *enable* (yellow), *step* (orange), and *direction* (green) pins of the motor.

Here we are using some pins in the [AUX-2 cluster](https://reprap.org/mediawiki/images/f/f6/RAMPS1.4schematic.png), which provides 5V and ground pins as well as the unused pins `D40` (green, *direction*), `D42` (orange, *step*) and `D44` (yellow, *enable*).

<p align="center" width="600">
<img src="images/building-log/extender-ramps.jpg">
<img src="images/building-log/extender-ramps2.jpg">
<img src="images/building-log/ramps-extender.jpg">
</p>

7. The extender can be configured with a DIP switch instead of jumpers. In this case we are using a *DRV8825* driver, so we set the last switch to enable 1/16 micro stepping.

<p align="center" width="600">
<img src="images/building-log/extender-dip-switches.jpg">
</p>

8. Connect the 6th motor to the extender.

<p align="center" width="600">
<img src="images/building-log/extender-motor.jpg">
</p>

9. Connect the LCD display smart controller to the RAMPS 1.4 board

```
missing image
```
