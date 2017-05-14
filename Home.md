# Progress

0506
1. http://alexba.in/blog/2013/06/08/open-source-universal-remote-parts-and-pictures/
2. setup IR receiver to the breadboard  
** schematics from above link does NOT fit to our ir receiver (data / voltage pin order)  
 -> refer to : http://www.raspberry-pi-geek.com/Archive/2014/03/Controlling-your-Pi-with-an-infrared-remote
3. setting up lirc following alexba.in blog
4. ir receiver setup successful!

0506 cont'd
1. setup IR emitter  
** used another 220 ohm resister between 5V - ir pin  
** more understandable : http://digitaljunky.io/control-your-home-appliances-from-the-web-using-a-raspberry-pi/
2. use irrecord to make new lircd.conf
3. test irsend -> Successful!  
?? how exactly should I be naming the irsend referred conf name?

0514  
- node version upgrade for pi zero : https://github.com/sdesalas/node-pi-zero  
** different from pi 3
- testing with node-lirc module...