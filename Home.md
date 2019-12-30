Welcome to the BrauSteuerung wiki!

# System
Ubuntu 19.10 (ARM) minimal/server

# IO Driver
/boot/firmware/usercfg.txt
  edit for device tree overlay:  
    `dtoverlay=w1-gpio,gpiopin=26,pullup=on`


manual:  
 lsmod   
   to list all loaded modules (as for w1 by overlay)  

 sudo modprobe w1_gpio  
 sudo modprobe w1_therm  

access:  
 cd /sys/bus/w1/devices  
  device  


# Wlan
 wpa_passphrase your-ESSID your-wifi-passphrase | sudo tee /etc/wpa_supplicant.conf  
  (done for HouseWald)  

connect (-B for background):  
 sudo wpa_supplicant -B -c /etc/wpa_supplicant.conf -i wlan0  

ip address:   
 sudo dhclient wlan0  

auto connect:  
 sudo cp /lib/systemd/system/wpa_supplicant.service /etc/systemd/system/wpa_supplicant.service  
 sudo nano /etc/systemd/system/wpa_supplicant.service   
  ExecStart=/sbin/wpa_supplicant -u -s -c /etc/wpa_supplicant.conf -i wlp4s0  
  #Alias=dbus-fi.w1.wpa_supplicant1.service  
 sudo systemctl enable wpa_supplicant.service  
 sudo nano /etc/systemd/system/dhclient.service   
´´´  [Unit]  
  Description= DHCP Client  
  Before=network.target  
  After=wpa_supplicant.service  
  
  [Service]  
  Type=simple  
  ExecStart=/sbin/dhclient wlan0  
  
  [Install]   
  WantedBy=multi-user.target  ´´´
 sudo systemctl enable dhclient.service  
  