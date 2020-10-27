## Prerequisite
> - [Raspberry Pi OS](https://www.raspberrypi.org/downloads/raspberry-pi-os/)
> - [balena Etcher](https://www.balena.io/etcher/)

- #### Burn img to micro sdcard
- #### Enable ssh
  ```
  touch /Volumes/boot/ssh  
  ```

- #### Insert micro sdcard into pi then set pi in the same network.  
  Easy way is connecting pi and computer using lan cable.
- #### Find pi's ip the connect via ssh. Default password is ***raspberry***
  ```
  ping raspberrypi.local
  ssh pi@raspberrypi.local
  ```
- #### Change setting if needed, then reboot pi
  ```
  sudo raspi-config
  sudo reboot
  ```
- #### Updates
  ```
  sudo apt-get update -y
  sudo apt-get upgrade -y
  ```
- #### If want to set wifi, you can find network list. Then set wifi in pi's config
  ```
  sudo iwlist wlan0 scan | grep ESSID
  sudo raspi-config
  ```



