# Nógrád

## Introduction

Nógrád is a small village in Hungary. I had inherited a weekend house here, I have renovated, and since Raspberry Pi is already born, it is a must, to used it to supervising and remote control the house. So, this is a small smart home project based on PHP.

## Requirements

1. Check themperatures inside and outside.
2. Target inside temperature shall be able to set on user interface.
3. Control heater based on target and real temperature.
4. Control lights from mobile as a hand remote control.
5. Electic system must provide full function when smart system is out of operation, without and manual back-up activity.
6. Electic system shall be safe in case of wrong operation of smart system.
7. User interface shall be accessable from far.
8. User interface shall be system independent. ( Desktop PC, Mobile, Tablet ) ( Android, iOS, Windows, Linux, ... )

## System design

Most widely compatible interface is web browser. For this, web server must be installed on Raspberry Pi.
To be accessable from anyhere, Free DNS is used to have a domain name what always point to my Raspberry Pi behind dinamic IP address.
For temperature sensing, the most widely used sensor is DS18B20. This can easily be read by command line, and easy to parse its value.
To control the heater a simple relay is used.

