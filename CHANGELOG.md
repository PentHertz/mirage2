version 1.3

* Python 3.12+ support (tested with 3.13 and 3.14): modules and scenarios are loaded with importlib (the imp module was removed in Python 3.12); invalid escape sequences fixed
* scapy 2.6 to 2.8 support: HCI\_Cmd\_Write\_Connect\_Accept\_Timeout, HCI\_Cmd\_Write\_LE\_Host\_Support and HCI\_Cmd\_LE\_Enable\_Encryption replace the names scapy removed, with a fallback to the old names on scapy 2.5
* Interpreter: Tab completion works with libedit-based readline (macOS, uv's standalone Pythons)
* Interpreter: starts without a usable physical keyboard (container, SSH, no kbd tools): parameter suggestions are turned off instead of crashing
* Fixed NameError / AttributeError on several code paths: BTLEJack send while connected, HackRF SCAN\_RSP advertising, empty BLE PDUs on non-HCI devices, Zigbee association response, Bluetooth L2CAP configuration response, IRma, PCAP device errors, configuration file errors, ir\_sniff

version 1.2

* Added InjectaBLE attack support, a new Bluetooth Low Energy attack allowing to inject packets into an established connection
	* New ButteRFly device, allowing to interact with injectaBLE firmware (nRF52840 dongle), compatible with multiple existing modules
	* BLE injection attack
	* Experimental attacks based on InjectaBLE: slave hijacking, master hijacking, Man-in-the-Middle
* Added experimental Software Defined Radio support for Bluetooth Low Energy and Zigbee
	* HackRF experimental device, compatible with advertising-related BLE modules and Zigbee modules
	* Software Defined Radio architecture, with multiple modulators/demodulators (GFSK / O-QPSK), encoders/decoders (BLE, Zigbee)
* Added Sniffle device support (version 1.5)
	* Bluetooth Low Energy sniffing
	* Bluetooth Low Energy Master
 	* Bluetooth Low Energy Advertiser
* Added esb\_mitm module, allowing to perform a Man-in-the-Middle attack targeting Logitech Unifying protocol
* Added three examples of scenarios: lightbulb\_injection (ble\_sniff scenario), lightbulb\_mitm (ble\_mitm scenario), logitech\_invert\_mouse\_mitm (esb\_mitm scenario)
* Added shortcuts feature, allowing to facilitate the use of complex modules
* Various bugfixes

version 1.1

* Added multiple protocol stacks: ESB, Mosart, Zigbee, Wifi, Infrared Radiations
* Added support for the following harware components: RFStorm, RZUSBStick, IRma, WiFi device
* Added multiple modules targeting the new protocols
* Added three examples of scenarios: keyboard\_hid\_over\_gatt, logitech\_unencrypted\_keystrokes\_injection, logitech\_encrypted\_keystrokes\_injection
