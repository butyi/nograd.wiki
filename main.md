## Introduction

Nógrád is a small village in Hungary. I had inherited a weekend house here, I have renovated, and since Raspberry Pi is already born, it is a must, to used it to supervising and remote control the house. So, this is a small smart home project based on PHP.

## Requirements

* RQ1 Check temperatures inside and outside.
* RQ2 Target inside temperature shall be able to set on user interface.
* RQ3 Control heater based on target and real temperature.
* RQ4 Control lights from mobile as a hand remote control.
* RQ5 User interface shall be accessible from anywhere far.
* RQ6 User interface shall be system independent. ( Desktop PC, Mobile, Tablet ) ( Android, iOS, Windows, Linux, ... )
* RQ7 Electric system shall be safe in case of wrong operation of smart system.
* RQ8 Electric system must provide full function when smart system is out of operation, without and manual back-up activity.
* RQ9 Smart system ECU shall survive usual long power cuts.

## Design

### System design

The system is designed based on requirements.

### Hardware design

For temperature sensing (RQ1), the most widely used sensor is DS18B20. This can easily be read by command line, and easy to parse its value.

To control the heater (RQ3) a simple relay is used.

To be the heater control safe (RQ7), both unintended on and unintended off shall be considered. 
* Unintended off (should be on, but off) is dangerous, because there is no de-icer function, water system, pipes will be frozen and broken in the house. To handle it well, a mechanical wall thermostat is applied which will serve the de-icer function in case of smart system does not work.
* Unintended on (should be off, but on) is also dangerous, because of overheat the house, creates high electricity cost, and maybe fire dangerous too. To handle it well, another mechanical wall thermostat is applied which will cut the heater circuit at the set temperature. This will still allow high cost, but can prevents overheat and fire. This is enough for first step.

For light control (RQ4), bistable relay was used. This relay can change its state by a pulse. The hard wired wall switch pulse and smart system pulse are connected parallel. When smart system does not operate, wall switch can give the pulse to control lights properly (RQ8).

Smart system ECU is powered by an 5V UPS board with a mobile battery (RQ9). Charged battery allows hours of operation for Raspberry Pi.

Heater state is checked by a 230V~ digital input. The cheapest solution was to order an 5V 2A power supply board. :-)

## Software design

Most widely compatible interface is web browser. (RQ6) For this, web server must be installed on Raspberry Pi.
User action are handled by JavaScript on client side and PHP code on server side (RQ2).

To be accessible from anywhere (RQ5), Free DNS is used to have a domain name what always point to my Raspberry Pi behind dynamic IP address.

Temperatures are read by crontab every 5 minutes, and values are stored in MySQL database. Lamp states are read by a demon every 500ms, and also stores real value in MySQL database. New value is only stored in database, if it is changed meantime. Database structure is in index.sql.

User interface is a simple responsive web page. User action is handled by JavaScript, and sent to server by Ajax method when needed. Normal user interface consist of index.php, index.css.

User interface updates values automatically in every second. This updates temperatures, heater state, and lamp states, and it is done by read from SQL database. Statistic values are read only at page load, not every 1 sec, due to data usage and speed considerations.

User action for temperature is stored in MySQL database only. Heater control runs in temperature read task. 

User actions for lamps has immediate effect to make pulse by pulse.php.

Control is only available for authenticated users. 

![screenshot_01.png](https://github.com/butyi/nograd/blob/master/images/screenshot_01.png)

For other web page visitors the current outside temperature and its statistic is visible.

![screenshot_02.png](https://github.com/butyi/nograd/blob/master/images/screenshot_02.png)

## Components

### Hardware components

* Raspberry Pi

![rpi.png](https://github.com/butyi/nograd/blob/master/images/rpi.png)

* Temperature sensor

![temp_sensor.png](https://github.com/butyi/nograd/blob/master/images/temp_sensor.png)

* IO module (with MCP23017)

![images/io_board.png](https://github.com/butyi/nograd/blob/master/images/io_board.png)

* Bistable relay board

![bistable_relay_board.png](https://github.com/butyi/nograd/blob/master/images/bistable_relay_board.png)

* UPS board

![ups.png](https://github.com/butyi/nograd/blob/master/images/ups.png)

* Lithium battery

* High current relay for heater

![high_current_relay.png](https://github.com/butyi/nograd/blob/master/images/high_current_relay.png)

* 5V power supply for sense heater state

![power_supply_board.png](https://github.com/butyi/nograd/blob/master/images/power_supply_board.png)

### Software components
* LAMP Web Server (including PHP, MySQL)
* crontab
* I2C engine (for MCP23017)
* One-wire engine (for temperature sensor)

## Safety

For heating under and over, two mechanical thermostats are applied as temperature limiters.

The light system is completely disabled by a main switch when nobody is in the house. Therefore, additionally to bistable relay, no more safety action is needed.

Web control is only available from local network (wifi pass needed) or only for authenticated users. 

Ajax requests are only executed if key matches. The key is generated by server with short expiry time. This is against unauthenticated direct call of Ajax requests.

In worst case, I can call the neighbor to step to my house and I can tell him what to do for safe state. :-)

