<p align="center"><img src=https://github.com/NightHawk32/BMF055-flight-controller/blob/master/images/shuttle_pins.JPG height=600 /></p>

### Pins For Copter Application

| BMF055 PIN    | Usage         |
| ------------- |-------------  |
|      | Motor 0 |
|       | Motor 1 |
| | Motor 2|
| | Motor 3|
| | Spektrum receiver TX |
| | bootpin (bridge to ground) |
| | LED |
| | UART TX |
| | UART RX |

Uart is used for bootloader and setting control loop parameters or radio configuration via Multiwii GUI. These settings are stored in the micro controller's flash via EEPROM emulation.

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