It is not recommended to use local static IP Addresses. If you wish to keep a known IP address, reserve a IP Address with your network's DHCP Server using the [NIC](https://en.wikipedia.org/wiki/Network_interface_controller) [MAC](https://en.wikipedia.org/wiki/MAC_address) address.

**Warning: Setting a incorrect IP Address may loose your connection with the device**

* Navigate to **/extensions/multiplug.ext.raspi.config/network/**
* Enter the static IP Address using the CIDR notation  [(What is CIDR?)](https://medium.com/@travisdotmedia/what-is-the-slash-notation-at-the-end-of-ip-addresses-8-16-24-d5c50ac57c5)
* Enter the Router IP Address
* Enter Domain Name Servers (8.8.8.8 is Google)
* Save
* Navigate to the new IP Address using your web browser

### I have lost connections to the device!
* If you device supports more than one NIC, for example WiFi, connect to the device using WiFi to continue setup.
* Reboot the device

## User Interface
![image](https://user-images.githubusercontent.com/14904422/223998272-9f2c8ae3-bf4f-4748-bd9d-db50d4f6b540.png)

## Also See
* [How to Set a DCHP IP Address](How-to-Set-a-DCHP-IP-Address)
