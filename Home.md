Welcome to the arduino-RF-433Mhz-ORNO-OR-GB-405 wiki!
![](http://sklep.orno-polska.pl/494-thickbox_default/or-gb-405-orno-polska-zestaw-bezprzewodowych-gniazd-sterowanych-pilotem.jpg)

# Explanation pilot code list

The default settings in the remote control sliders all DIP 5 to ON or 11111 

A ON : [11111][0FFFF][F0]
tri-state = `111110FFFFF0` binary = `111111111100010101010100` decimal = `16762196`

A OFF: [11111][0FFFF][0F] 
tri-state = `111110FFFF0F` binary = `111111111100010101010001` decimal = `16762193`

B ON : [11111][F0FFF][F0]

B OFF: [11111][F0FFF][0F]

C ON : [11111][FF0FF][F0]

C OFF : [11111][FF0FF][0F]

D ON : [11111][FFF0F][F0]

D OFF : [11111][FFF0F][0F]

E ON : [11111][FFFF0][F0]

E OFF : [11111][FFFF0][0F]


#Explanation tri-state to binary and to decimal

Captured encoding RF remote control with the receiver RF433Mhz. DATA pin is connected via a resistor to the sound card for audio input and ground. After pressing the remote control to record the sound of the waves sent by the receiver 433Mhz using Audacity.

![](http://i0.wp.com/tinkerman.eldiariblau.net/wp-content/uploads/2013/03/00A1-codes.jpg)


![](http://i0.wp.com/tinkerman.cat/wp-content/uploads/2013/02/3tribits1.jpg?resize=500%2C155)

# binary = tri-state

* 00 = 0
* 11 = 1
* 01 = F 

# binary = decimal
* 111111111100010101010100 = 16762196
* 111111111100010101010001 = 16762193
* etc

You must use the online converter e.g http://www.binaryhexconverter.com/binary-to-decimal-converter