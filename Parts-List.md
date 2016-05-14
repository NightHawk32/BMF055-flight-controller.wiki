In principal this Software could be used for almost any kind of quadrocopter, but this document lists all components for my specific build. So in fact the BMF055 flight controller can control any ESC, which supports the OneShot protocol, which allows various motor setups.

**Electronics:**
* **Debugger:**
My preferred ones are debuggers by segger, since they offer wide application support (Eclipse,AtmelStudio,TrueStudio,...) and do really fast debugging and downloading. For students the [JLinkEdu](https://www.segger.com/j-link-edu.html) may be the best option, but Segger also offers the [J-Link LITE](https://www.segger.com/jlink-lite-cortexm.html), which will do fine for Cortex MX chips.
* **ESCs:** The ESC should provide enough current for the chosen motors, in this case for 3D flying requires a little higher current, since reversing the motor direction can cause quite high current peaks. So about 12A should be enough. At the moment only OneShot support is tested for this software, since it enables faster refresh rates it is recommended anyway. For this specific build two options are possible: the [KISS 18A 3D](http://flyduino.net/KISS-ESC-2-4S-18A-v12-3D-Version) and the [DYS 16A](http://www.dys.hk/ProductShow.asp?ID=149). The DYS ESC support BLHeli firmware and offer additional setup and tuning via BLHeli Suite.
* **Motors** - In this build a 1306 type motor was chosen. This is suitable for small quads and also for 3D flying with suitable propellers. Here the [Tiger MT1306 3100kV](http://www.rctigermotor.com/html/2013/Professional_0912/41.html) or the DYS BX1306 3100kV or 4000kV are offer good performance. The DYS motors tend to consume a little more current.
* **Power Supply**
* **BMF055** The LGA28 package is quite dificult to solder for prototypes, so I used the BMF055 shuttle board, which offers 2.54 pitch pin headers. ![ test](https://github.com/NightHawk32/BMF055-flight-controller/blob/master/images/bmf055.jpg | width=100)
* **RC Receiver** (SAT)
* **USB-Serial adapter**
* **Battery** - LIPO 100mAh 3S 
* **2 x LED** 

**Mechanical Setup:**
* **Frame** 220size from Nanoheli.net
* **Propellers** 45x40 3D
* **Canopy** 