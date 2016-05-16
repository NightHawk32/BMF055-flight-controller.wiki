### Shuttle Board Pin-Out
<p align="center"><img src=https://github.com/NightHawk32/BMF055-flight-controller/blob/master/images/shuttle_pins.JPG height=600 /></p>

### Pins For Copter Application

| BMF055 PIN    | Usage         |
| ------------- |-------------  |
| PA22          | Motor 0       |
| PA23          | Motor 1       |
| PB00          | Motor 2       |
| PB01          | Motor 3       |
| PA21          | Spektrum receiver TX |
| PA28          | bootpin       |
| PA24          | LED           |
| PB16          | UART TX       |
| PB17          | UART RX       |

If a Bootloader is installed bootpin has to be pulled low at startup to enter the bootloader.  


Uart is used for bootloader and setting control loop parameters or radio configuration via Multiwii GUI. These settings are stored in the micro controller's flash via EEPROM emulation.


### Motor Layout
This image shows which motor is assigned to which pin in software and which rotation direction is expected. The arrow in the middle represtents the forward flight direction.
<p align="center"><img src=https://github.com/NightHawk32/BMF055-flight-controller/blob/master/images/motor_layout.JPG height=300 /></p>

### Pins For Internal Usage
These pins are blocked and can be re-used for other purposes under some curcumstances. In this software build a double usage of pins is avoided. So these pins are for Sensor internal use only:
   
| BMF055 PIN    | Usage           |
| ------------- |-------------    |
| PA19          | sensor SPI MISO |
| PA16          | sensor SPI MOSI |
| PA17          | sensor SPI SCLK |
| PA18          | SPI CS1         |
| PA27          | SPI CS2         |
| PB23          | interrupt 1     |
| PB03          | interrupt 2     |
| PA30          | SWCLK SWD prog  |
| PA31          | SWDIO SWD prog  |