In principal this Software could be used for almost any kind of quadrocopter, but this document lists all components for my specific build. So in fact the BMF055 flight controller can control any ESC, which supports the OneShot protocol, which allows various motor setups.

**Electronics:**
* **Debugger:**
My preferred ones are debuggers by segger, since they offer wide application support (Eclipse,AtmelStudio,TrueStudio,...) and do really fast debugging and downloading. For students the [JLinkEdu](https://www.segger.com/j-link-edu.html) may be the best option, but Segger also offers the [J-Link LITE](https://www.segger.com/jlink-lite-cortexm.html), which will do fine for Cortex MX chips.
* **ESCs:** The ESC should provide enough current for the chosen motors, in this case for 3D flying requires a little higher current, since reversing the motor direction can cause quite high current peaks. So about 12A should be enough. At the moment only OneShot support is tested for this software, since it enables faster refresh rates it is recommended anyway. For this specific build two options are possible: the [KISS 18A 3D](http://flyduino.net/KISS-ESC-2-4S-18A-v12-3D-Version) and the [DYS 16A](http://www.dys.hk/ProductShow.asp?ID=149). The DYS ESC support BLHeli firmware and offer additional setup and tuning via BLHeli Suite.
* **Motors:** - In this build a 1306 type motor was chosen. This is suitable for small quads and also for 3D flying with suitable propellers. Here the [Tiger MT1306 3100kV](http://www.rctigermotor.com/html/2013/Professional_0912/41.html) or the DYS BX1306 3100kV or 4000kV are offer good performance. The DYS motors tend to consume a little more current.
* **Power Supply:**
* **BMF055:** The LGA28 package is quite dificult to solder for prototypes, so I used the BMF055 shuttle board, which offers 2.54 pitch pin headers. All required pins are routed to the pinheaders and it also includes an 32kHz Crystal for additional precision, filtering capacitors and a reset pullup.   
<p align="center"><img src=https://github.com/NightHawk32/BMF055-flight-controller/blob/master/images/bmf055.jpg height=300 /></p>
* **RC Receiver:** Currently only serial receiver connection is supported for spektrum compatible sattelite receivers. For testing a Orange RX110 was chosen.
* **USB-Serial adapter:** Since the SAMD20 only offers USART communication a USB/serial adapter is necessary. For example the [Sparkfun board](https://www.sparkfun.com/products/9716) on basis of the FT232RL is a good choice, but any other coverter chip such as the silabs CP210x will do the job, as long as it offers 3.3V levels.
* **Battery:** Depending on the motor setup and the weight of the copter another type of battery may be necessary. This specific build accepts 2-3S Lipo at least 35C. For 3D flying the additional voltage of 3 cells imporves performance. For for long flying times 2S with 5040 propellers can be used. Around 1000mAh should be sufficient.
* **LED:** To make the quad more visible in flight LEDs can be added in the front and in the back. Normal 12V flexible LED stripes can be used and can be directly connected to the flight battery.

**Mechanical Setup:**
* **Frame:** 
* **Propellers:** 45x40 3D
* **Canopy:** 