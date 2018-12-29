* `touch /ssh` - on boot partition
* `vi wpa_supplicant.con` - on boot partition
* `apt-get install apt-file screen`
* `apt-file update`
* `gpio readall`

## wifi ##

*/etc/wpa_supplicant/wpa_supplicant.conf*:

    ctrl_interface=DIR=/run/wpa_supplicant GROUP=netdev
    update_config=1
    country=PL
    
    network={
            ssid="YOURSSID"
            scan_ssid=1
            psk="yourpassword"
    }
