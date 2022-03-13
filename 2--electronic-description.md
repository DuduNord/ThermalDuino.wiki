The electronic is based on 3 boards and 3 MCU. It is also connected to a big Nextion display to ease the HMI.

The main CPU is an ESP32 WROOM board. It does manage all the regulation, and some communication.

The medium board is with a Arduino ProMicro that manage the temperature sensors (few DS18B20, one per pin and the 2 MAX for PT1000) and the communication with the wood boiler (RX only). This Arduino is connected to the ESP32 as an I2C slave. 

The low level board is the main power board. It does handle all the pumps and mixing valves. It does also communicate with ESP32 through the same I2C bis, also as a slave. The Arduino does also manage the bidir LIN interface with the remote thermostat and reporte different info to and from the thermostat. The power functions are:
* Main pump power. This pump has 3 speeds and could consume around 70W from the main power grid (230v ac)
* Mixing valve.
* All or nothing valve