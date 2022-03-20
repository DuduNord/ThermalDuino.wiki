# MAIN SYSTEM
The main system wil have 3 kind of interraction :
1. it will have a rotary knob + switch, to avoid the interraction of many buttons (the idea is to avoid the end-user to have to use a large keypads or mayn kind of buttons). The rotary knob will be used to move and interract with the system, by going into different menus. Each menu/submenu will be dicted with a voice that will say the menu name. Then the end-user will be able to hear where he is and change some parameters if needed.
2. it will also have a large display (Nextion to get an easy HMI) to be able to easy configure the system (can be done by the person who install the system, on a normal display and display large informations, like temperature values. Character size/colors will have to be set/customized end-user by end-user. If possible, the system can also display some curves based on log data, stored in a SDcard.
3. to ease the interraction with the water/heating valves/pumps, the electronic system will turn ON/OFF some LEDs to indicate where are the selected pump. Simple example : to add some water into the circuit or turn on/off a water circuit, the end user can go into a specific menu and select (through the vocal information) the valve he wants. Then the system will make blinking one or few LEDs to indicate where is/are the valve(s) to activate. It can be also possible to add 2 switchs per valve (to be defined) to sense if the valve is open or closed. If none of the switch are activated, then the valve will be in a "uncertain" position. The system will be able to say then if the valve is open, closed or in the middle. This will use 1wire GPIO breadboard that can be either input or output. A pairing will be needed to know which GPIO of which board will be with which valve (LED or sensor)

# THERMOSTAT
The thermosta is connected through a LIN interface, that provide the data and the power. The main function of the thermostat is to sense the temperature of the room and sent it to the system. There is also a potentiometer to adjust the temperature target by +/-3~4 steps. The thermostat will also display through 3 RGB leds some state information (heating floor/radiator forced ON, forced OFF, or following the daily/weekly programm). The color will have to be adjusted depending on the end-user preference. It could be possible to configure the current and information to display from the main system, during the installation. Some specific "order" will have to be send. A small buzzer will play some sounds when the button will be pressed. If possible the frequency will also change to play some melody based on the info displayed and the interraction with the end-user

# REMOTE CONNECTION
The system is based on an ESP32 that has wifi. It could then send/receive some information/order through MQTT. Example would be to star/stop some commands or get some info through some home assistant. 
It could also use the wifi to synchronise the RTC clock through a public server.
For some case where there is no wifi, the system could generate its own wifi to be able to connect a smartphone/laptop to the system, through a dedicated server, to programm some parameters "online".
It could be also useful to use a LORA link to push some message to a remote server (another ESP32) that would have its internet connection. This would not allow a "real" time communication but can be used to remotely programm/check the system.

# KNOB MENU
The rotary knob menu would be described like this : 
1. INFORMATION
Will say and show on the display the different temperature and the position of the valves. 
1. VALVE POSITION
Will say one after each other the valve names (solat, floor, radiator, main water, etc) and will blink the corresponding LED(s). If the breadboard is not connected, it will say that the LED is not connected.
1. CONFIGURATION
This will be a list of all possible basic configurations like temperature setup, starto or stop the different functions, force some pumps etc. There will be an advanced menu at the end of the basic menu

To go out of a menu and go to the higher level, a long press will be possible at any time. A short + a long press will go to the highest level menu.

# NEXTION DISPLAY MENU
The display will be a bit more complicated as it has to interract with the ESP32 but also will be used to display some information requested by the rotary knob. It may need a dedicated wiki page.