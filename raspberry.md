## Start ##

1. Edit boot partition.

* `touch /ssh`
* userconf.txt: `pi:$6$b5EQi4N8aQEEvZqk$Rl1FGECxv5eInua1rpUaGYpXwZ5xFf49IFcBPBwUIzowaWbb5nGdD0GZGl2L4gSmVTzHaQfCvf/JDNvSSMhjF0`
* `vi wpa_supplicant.con`

2. Login with ssh as pi raspberry.

* `apt-get install apt-file screen`
* Change password: `passwd`
* `apt-file update`
* `gpio readall`

## Camera ##

    raspi-config
    sudo modprobe bcm2835-v4l2
    apt-get install zbar-tools
    zbarcam --nodisplay --prescale=320x240

    // don't request buffs here:
    static int v4l2_probe_iomode (zbar_video_t *vdo)


## Wifi ##

*/etc/wpa_supplicant/wpa_supplicant.conf*:

    ctrl_interface=DIR=/run/wpa_supplicant GROUP=netdev
    update_config=1
    country=PL
    
    network={
            ssid="YOURSSID"
            scan_ssid=1
            psk="yourpassword"
    }
