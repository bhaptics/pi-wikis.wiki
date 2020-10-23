## connect pi

#### to connect. 
 - test for connection 
   ```
   ping raspberrypi.local 
 - connect pi via ssh 
   ```
   ssh pi@raspberrypi.local

## sharing files pi and mac
 - install netatalk on pi
   ```
   sudo apt-get install netatalk   
 - check pi's ip address 
   ```
   ifconfig 
 - connect from mac terminal 
   ```
   open afp://ipaddress
 