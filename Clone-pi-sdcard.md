- #### unmount and write
  - find drive  
    ```
    diskutil list
    ```
  - unmount
    ```
    diskutil unmountDisk /dev/disk2
    ```
  - make image
    ```
    sudo dd if=/dev/disk2 of=~/pi_os_201010.img
    ```
- #### burn
  if you can use balena Etcher, use it
  
  or 

  - #### unmount and burn
    ```
    diskutil unmountDisk /dev/disk2
    sudo dd if=~/pi_os_201010.img of=/dev/disk2
    ```

---
#### ref
- https://beebom.com/how-clone-raspberry-pi-sd-card-windows-linux-macos/