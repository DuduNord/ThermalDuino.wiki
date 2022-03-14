The electronic is based on 3 boards and 3 MCU. It is also connected to a big Nextion display to ease the HMI.

The main CPU is an ESP32 WROOM board. It does manage all the regulation, and some communication.

The medium board is with a Arduino ProMicro that manage the temperature sensors (few DS18B20, one per pin and the 2 MAX for PT1000) and the communication with the wood boiler (RX only). This Arduino is connected to the ESP32 as an I2C slave. 

The low level board is the main power board. It does handle all the pumps and mixing valves. It does also communicate with ESP32 through the same I2C bis, also as a slave. The Arduino does also manage the bidir LIN interface with the remote thermostat and reporte different info to and from the thermostat. The power functions are:
* Main pump power (3 in my system). This pump has 3 speeds (selected manually) and could consume around 70W from the main power grid (230v ac in my case). The Arduino does turn it ON trough a triac+opto.
* Mixing valve (2 in my system). This kind of valve is a low power one, around 4w, then low speed. There is 2 directions, to open and close, so 3 wires + the earth. Thanks to the low current (4W under 230vAc), the motor can be drivent a solid state relay. Each direction then does use such electronic relay that already integrate the galvanic isolation.
* All or nothing valve (1 in my system). This valve is a bit specific. This is a 2 position/2 way valve : if you apply a 230v, the valve is opening into a position thanks to a 4w motor. If the power is stopped, the valve is closing mecanically due to a spring. So to keep it open in one direction, you need to keep the power applied, lkke a relay in fact. Due tl the low power, this is the same electronic than the mixing valve, but only one solid state relay
* Current measurent (one general for motor only).