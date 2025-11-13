This is a controller for an observatory roof. It has a simple relay output 
that generates a short pulse to control the motor. 
It also supports end switches for open and close positions of the roof

The firmware connects to a local WiFi network and provides a webpage to control the roof
and shows if the roof is open or closed.
The network credentials are read via a provisioner also hosting a webpage at first.
The credentials are stored in non volatile memory and get used for future connects.
Look for the SSID "Sternwarte Provisioning" and connect to it.
Open a webbrowser and navigate to 192.168.4.1
