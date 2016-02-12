2.1 What is Bluetooth?

Bluetooth is a computing and telecommunication industry specification that describes how mobile phones, computers and PDA's can be easily interconnected with each other and with home and business phones and computers using a short wireless connection.

Technical Features   
* 2.4 GHz ISM Open Band   
 * Globally free available frequency   
 * 79 MHz of spectrum = 79 channels   
 * Frequency Hopping & Time Division Duplex (1600 hops/second)   
* 10-100 Meter Range   
 * Class I – 100 meter (300 feet)   
 * Class II – 20 meter (60 feet)   
 * Class III – 10 meter (30 feet)   
* 1 Mbps Gross Rate   
* Simultaneous Voice/Data Capable

Usage Models   
* Headset – hands free cell phone (road, office, car)   
* 3 in 1 Phone – intercom (no charge), portable phone (fixed line charge),   
                    cellular       Office-->LAN/PSTN 	Home-->PSTN   
* Internet Bridge – Network access point, for mobile internet browsing   
* Automatic Synchronizer – Background syncs between PC & PDA, Phone & PC.   
* Instant Postcard – digital camera send to cell phone   
* Interactive Conference – Exchange business cards & data in meetings   
* Wireless Workplace – Peripherals connect to your PC or LAN without wires

Future Usage Scenarios   
* Home Automation   
* Home Entertainment/Games   
* Electronic Commerce/M-Commerce   
* Industrial Control   
* Surveillance   
* Access Control   
* Location Based Services   
* Current Trials: Shopping Malls, Train Stations

2.2 The Bluetooth Specification
Bluetooth Profiles   
* Profiles implement usage models   
* Profiles will use 1 or more protocols   
* Qualification based on set of profiles provided

Profiles and Services   
* An application that provides a capability to another device, e.g. printing, LAN Access, synchronization, etc.   
* Bluetooth profiles define core services   
* Programmers can write new services

Fig 2.2 Bluetooth profiles and services
 
2.3	Bluetooth Basics

Fig 2.3 Bluetooth basics


2.4 Java API for Bluetooth Wireless Technology (JABWT)

JABWT – JSR-82   
* Independent of Stack & Radio   
* Will Support These Layers:   
 * HCI, L2CAP, SDP, RFCOMM, OBEX   
* And These Profiles:   
 * Generic Access Profile (GAP)   
 * Service Discovery Application Profile (SDAP)   
 * Serial Port Profile (SPP)   
 * Generic Object Exchange Profile (GOEP)   
* JABWT provides the following:   
 * Register services   
 * Discover devices   
 * Discover services   
 * Establish RFCOMM, L2CAP & OBEX Connections   
 * Conduct these activities in a secure fashion   
* 2 packages:   
 * javax.bluetooth (13 classes/interfaces)   
 * javax.obex (8 classes)   
* Both are optional J2ME packages for  devices based on CLDC   
* Both depend on javax.microedition.io

2.5 Bluetooth Control Center (BCC)   
* Part of JABWT specification   
* No client access to it   
* Main purpose – to prevent one application from adversely affecting another application   
* Handles all security related operations, PIN mgmt for pairing, etc.   
* Handles setting & modifying a device’s properties, such as name, list of trusted devices, etc.   
* Use LocalDevice.getProperty() to retrieve device properties

2.6 Bluetooth Security Levels   
* Only a device is authenticated, not its user   
* Bluetooth security not intended to replace other software security methods   
* Network security still needed to control access to LANs   
* Bluetooth wireless technology not built for secure e-commerce transactions   
* Higher level application security is necessary   
* Discoverable mode and BlueSnarfing



Fig 2.5 JABWT Bluetooth Security requirements





