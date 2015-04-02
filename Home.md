#OpenEMan wiki
Welcome to the OpenEMan wiki. OpenEMan stands for Open source Energy Management and that, in short is what this project aims to be. The aim of this project is to create a open source software and hardware solution to manage energy in a premises. The client's will be connected to various energy producers and users along with the heating systems and will be in communication with the server via WiFi.  

##Hardware
###WiFi
The hardware we are using as a server is a [Rasberry Pi B+](http://www.raspberrypi.org/products/model-b-plus/). The client side hardware we are using is a [Spark Core](https://www.spark.io/). We also hope to expand the project to monitor and eventually manage systems that don't have access to Wifi using low powered radio. 

###Low powered radio
nRF24l01-PA-LNA

Router:
Arduino Pro Mini (ATMega328p)
nRF24l01-PA-LNA
DS1302 Real-time Clock
Li-Po battery + solar panel + charge controller (unsure of models)

Lake Level Sensor
Arduino Pro Mini (ATMega328p)
nRF24l01-PA-LNA
DS1302 Real-time Clock
MAX485
PTM/N/RS485 (pressure sensor)
Li-Po battery + solar panel + charge controller (unsure of models)
##Software
The server side of the project will be a modified version of [Open Energy Monitoring](http://openenergymonitor.org/emon/).The web visualization part of the project will use Open Energy Monitoring's partner [Emoncms](http://emoncms.org/).

##Developers
###Current Developers
The main dev for this project is Michael Oddie, [0ddie](https://github.com/0ddie) on github. A placement year student from [Aberyswyth University Computer Science Department](http://www.aber.ac.uk/en/cs/) working at the Centre for Alternative Technology.
  
The original idea for the project and the project manager is Adam Tyler. Also working at the Centre for Alternative Technology.

Carlos Alonso Gabizón [cagabi](https://github.com/cagabi) on Github,is another developer. Also working at the Centre of Alternative Technology.

There are also four final year project student's all from [Aberyswyth University Computer Science Department](http://www.aber.ac.uk/en/cs/).

They are managed by [Colin Sauze](http://users.aber.ac.uk/cos/home/index.php).

Aleksandra Badyd who is working on a Thermostat Display Console.  

Tim Stableford who is working on a Lake level monitoring system.  

Jonathan (Jonty) Newman who is working on secure monitoring of remote systems over the internet - encryption of internal data links and gateway software.

Stuart Thomas who is working on the secure monitoring of remote sensors over
the  internet and encrypting and securing external access.

###Past Developers
Marnoch Hamiltions Jones- Previous developer, also on a student placement.
Michael Tillson - Previous developer, also on a student placement.

##History
The project was previously developed by Marnoch Hamilton Jones. He attempted to use low powered radio to communicate between the nodes and the server but found it unreliable so when Michael came aboard the communications specification was altered to use WiFi instead of low powered radio.

 
