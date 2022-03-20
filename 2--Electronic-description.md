The electronic is based on 3 boards and 3 MCU. It is also connected to a big Nextion display to ease the HMI.

### MAIN CPU

The main CPU is an ESP32 WROOM board. It does manage all the regulation, and some communication.

### SENSOR ARDUINO 

The medium board is with a Arduino ProMicro that manage the temperature sensors (few DS18B20, one per pin and the 2 MAX31865 for PT1000) and the communication with the wood boiler (RX only). This Arduino is connected to the ESP32 as an I2C slave. 

### MOTOR CONTROL ARDUINO

The low level board is the main power board. It does handle all the pumps and mixing valves. It does also communicate with ESP32 through the same I2C bis, also as a slave. The Arduino does also manage the bidir LIN interface with the remote thermostat and reporte different info to and from the thermostat. The power functions are:
* Main pump power (3 in my system). This pump has 3 speeds (selected manually) and could consume around 70W from the main power grid (230v ac in my case). The Arduino does turn it ON trough a triac+opto.
* Mixing valve (2 in my system). This kind of valve is a low power one, around 4w, then low speed. There is 2 directions, to open and close, so 3 wires + the earth. Thanks to the low current (4W under 230vAc), the motor can be drivent a solid state relay. Each direction then does use such electronic relay that already integrate the galvanic isolation.
* All or nothing valve (1 in my system). This valve is a bit specific. This is a 2 position/2 way valve : if you apply a 230v, the valve is opening into a position thanks to a 4w motor. If the power is stopped, the valve is closing mecanically due to a spring. So to keep it open in one direction, you need to keep the power applied, lkke a relay in fact. Due tl the low power, this is the same electronic than the mixing valve, but only one solid state relay
* Current measurent (one general for motor only). To be sure that the 3 pumps are functional, we can measure the global current consumed by the motor. For this I use a isolated current sense from MPS (MC180x). I do not expect to detect the 4W motors but the sustem can drive each and every pump to detect if it works or not, and with some calibration, detect the speed. The sensor does output an analog signal that will mimic the AC current, then a 50hz signal in my case. The Arduino will need to sense quickly the AC signal to detect the mkn and max value/current. As this can be ressource demanding, this would be detected only on request, like a system startup or on request/self test.
* Mixing valve detection. We need to sense the position of the valve, at least to detect the "completely closed" position. Some of the valve could have some integrated switch, to provise the 0% or 100% position. Mine does not have this. The idea is then to detect if the valve does consume some current or not.  If the valve is in closed position, it is not anymore possible to move it because it has a mechanical switch that disconnect the main grid from the motor. We are using this "disconnection" to detect then the open/close position. The idea is to use an optocoupler to see if the current is going through the motor. If the motor is not moving, there is no current and the optocoupler is remaining off. In this case, we know that the motor is at its extreme position when we try to open/close the valve but then we do not see the output of the optocoupler toggling. The electronic has to "clamp" the current into the optocoupler so a zener diode is implemented in parallel. If the current in the motor is higher than the optocoupler max current, the zener diode will take the extra current. In the reverse direction (2nd half of the sinus wave), the zener diode will act as a simple diode. 
* ZeroCrossingDetection (ZCD). To get everything synchronised with the main AC grid, we need a ZCD. Thanks to the schematic from this website "https://dextrel.net/dextrel-start-page/design-ideas-2/mains-zero-crossing-detector".

### THERMOSTAT

Regarding the remote thermostat, this is a baord that I have to make to fit into the initial board with the initial cover. It does have 3 REDs LEDs, a temperature sensor and a potentiometers. It also have a communication based on a trasnformer + some digital ASK/FSK on top. As I did not have the protocole and the way to use it, I made mine. The link has to deliver the power from the main system to the remote thermostat through only 2 wires (no way to add more cable). So I had to use a LIN interface. And then I bring some other things
* The temperature sensor has been placed at the same location and is a simple DS18B20
* The MCU is a new ATTINY1614 that is really simple to use through its single wire programming protocole
* The RED LEDs are replaced by 3 digital LEDs to make RGB. Then the color can be adjusted based on the end-user preference. We could also use 2 different colors to show different informations (like one color per mixing valve)
* The potentiometer has the same location and catacteristics, no real modification here.

Now that everything is "set" in hardware, we need to get everything comunicating all together..