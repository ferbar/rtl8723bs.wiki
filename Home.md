issues:
this module doesn't work with wpa_supplicant >= 2.5.74

Update #2 for wpa_supplicant version 1.2.6:
wpa_supplicant -u = fail
wpa_supplicant -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf = working

this is the wpa_supplicant commit which broke our kernel module:
https://w1.fi/cgit/hostap/commit/?id=14220fe64c4e8180380d9fd15a985aa699b00e2f


wpa_supplicant -u -d gives a lot of output, however I don't understand the device - states, yet. But you can see that the device is sent to INTERFACE_DISABLED near scan lines (which triggers the wpa_bss_flush() ). Have a look at the line

Scan completed in 0.000276 seconds
An usb wifi takes 1.2 seconds to complete the scan.



https://github.com/jwrdegoede/rtl8723bs/commit/3dba47f12f8f3faadde8263a8ebbac673c6db87d

