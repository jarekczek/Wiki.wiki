
## świeżo po instalacji debiana ##

    recovery: /etc/sudoers: jarek ALL=(ALL) ALL
    sudo apt-get update --allow-releaseinfo-change

/etc/apt/sources.list
deb http://ftp.pl.debian.org/debian squeeze main contrib non-free
deb-src http://ftp.pl.debian.org/debian squeeze main contrib non-free

potrzebne pakiety:
sudo apt-get install apt-file man curl dnsutils net-tools ngrep nload screen smartmontools smbfs sysv-rc-conf cifs-utils p7zip-full unrar ntp
developerka:
gcc
graficzne:
gnome-commander

## dns ##

If dns fails (nothing works, but `curl -v -4 google.pl` works), fix ip6 issue of some routers with:

    resolv.conf:
      options single-request

## zbar ##
sudo apt-get install libmagickwand-dev
sudo apt-get install xmlto
./configure --without-gtk --without-qt --without-python

## pbntools ##
sudo apt-get remove libgcj10
sudo apt-get install sun-java6-jre gawk curl

## vi ##

- `b` previous word
- `u` undo
- `w` next word
- `/searchterm`
- `:122` goto line number
- `:e xxx` open file (or file browser with .)
- `:s/what/replacement/` (`n` - next, `N` - previous)
- `:set ic`, `:set noic` toggle case sensitivity for search
- `:%s/what/replacement/gc` (`g` for global, `c` for confirm)

## badblocks ##

`badblocks -c 1000 -s -vwt random /dev/sdb` - niszczy zawartość dysku

## cups lexmarkz600 ##
rozpakować drivery i zainstalować oba pliki deb
pakiety samba cups libstdc++5 lynx usbutils
lynx localhost:631 - dodać drukarkę koniecznie ze sterownikiem z600
można przetestować poleceniem lp -dZ615 test.txt
smbd.conf max protocol=NT1 [tmp] path=/tmp
useradd jarek - samba płacze, jak nie ma user w linuxie
smbpasswd -a jarek
sprawdzić, czy winda łączy się z zasobem tmp
net use \\192.168.56.101\lexmark_z600_series /user:jarek
drukować przez sambę
czasem są problemy, że użytkownik dostępowy nie ma prawa zapisywać do spool directory i tworzą się tam pliki zerowe

## exim4 ##

dpkg-reconfigure exim4-config, then choose smarthost for sending through external host

`/etc/email-addresses`: configure which smarthost account to use as sender

`/etc/exim4`: update-exim4.conf.conf passwd.client

`exim -qf` force queue run

smarthost działa tylko na swojej domenie, czyli można tylko wysyłać do niego samego

- `exim4 -Mvb 1gieyo-0004p1-WC` - pokaż body danego maila z kolejki
- `exim4 -bp | exiqsumm` - pokaż kolejkę, zrób podsumowanie
- `exim4 -Mrm <messageId>` - usuń maila z kolejki
- `exiqgrep -r root` - pokaż kolejkę, ale tylko dla adresata root
- `echo hello | /usr/sbin/exim4 -d xxx@yyy.pl >/tmp/exim.txt 2>&1`
- `exim -bp | exiqgrep -i | xargs exim -Mrm` clear whole queue

## PXE network boot (bootp) ##

1. `apt-get install bootpd tftpd-hpa tftp-hpa`
1. `vi /etc/bootptab`
  bf - nazwa pliku obrazu, zawsze pxelinux.0, dh - katalog z plikami boot (nic nie daje poprzedzenie go slashem, trzeba mieć mapę dla osiągnięcia ścieżek absolutnych), ip - dla klienta, sa - adres serwera tftp, ha - mac klienta
  
       client:\
       hd=tftpboot/debian_8_7_1:\
       bf=pxelinux.0:\
       ip=192.168.33.235:\
       sm=255.255.255.0:\
       sa=192.168.33.35:\
       gw=192.168.33.1:\
       ds=192.168.33.1:\
       ha=0008545419cb
  
  Po edycji tego pliku nie trzeba robić nic specjalnego, bootpd sam się odświeża.

1. `bootpd`
1. `/etc/init.d/tftpd stop` serwis backgroundowy ma problemy z dostarczaniem odpowiedzi
1. `in.tftpd -L -p --map-file /tftpboot/tftpmap.txt` - zawsze serwuje root, można ewentualnie ograniczyć prefiksy ścieżek przez parametry _directory_
1. na serwerze tftpd musi być rozpakowany plik obrazu z https://www.debian.org/distrib/netinst#netboot (`netboot.tar.gz`). Jak próbowałem podrzucić mu clonezilla.iso, to się buntował (Could not boot image: Exec format error (http://ipxe.org/2e008001)). mini.iso tak samo padł. netboot.tar.gz musi być na linuxie, bo ma linki.
1. plik `tftpmap.txt` opisany w `man tftpd` musi przekierowywać żądania na absolutne ścieżki, np.:
      r .* /\0
  Dlatego w konfiguracji bootpd nie podawałem żadnej ścieżki - ścieżkami zajmuje się skrypt mapujący.

### Using dhcpd ###

Na bullseye (2022) nie zadziałało mi bootp. Zadziałało przez dhcpd.

1. Zainstalować isc-dhcp-server.
1. vi /etc/dhcp/dhcpd.conf`
   - zdefiniować subnet
   - dodać wpis hosta:

         group {
           host {
             hardware ethernet 00:...;
             filename "/root/bootp/pxelinux.0";
             fixed-address 192.168.2.7;
           }
         }

1. zdefiniować ip: `ip address add 192.168.2.1/24 dev enp6s0`
1. uruchomić `dhcpd -f -d`
1. uruchomić `in.tftpd -L -v --user root`
1. postępy śledzić w `tail -f /var/log/daemon.log` lub `tcpdump -i enp6s0 -A`

## clonezilla ##

W pliku `txt.cfg`:

    label clonezilla
      kernel clonezilla/live/vmlinuz
      append initrd=clonezilla/live/initrd.img boot=live union=overlay username=user config components quiet noswap edd=on nomodeset nodmraid noeject locales= keyboard-layouts= ocs_live_run="ocs-live-general" ocs_live_extra_param="" ocs_live_batch=no vga=788 net.ifnames=0  nosplash i915.blacklist=yes radeonhd.blacklist=yes nouveau.blacklist=yes vmwgfx.enable_fbdev=1 fetch=tftp://192.168.33.35/filesystem.squashfs

W mapie tftp:

    #re /tftpboot/clonezilla//syslinux/ldlinux.c32 /tftpboot/clonezilla/syslinux/ldlinux.c32
    r filesystem. /tftpboot/clonezilla/live/filesystem.
    re .* /\0

clonezilla muszę wrzucić do głównego udostępnianego folderu.

## wakeonlan ##

do crona dopisać: 
@reboot root /sbin/ethtool -s eth0 wol g

## SVN ##

    svn create katalog
    vi katalog/conf/svnserve.conf - anon-access=write
     svnserve -d --foreground -r .

## bonsoft.nazwa.pl / tiktalik ##

apt-get install sysv-rc-conf exim4 mutt apt-file dnsutils emacs screen man sharutils net-tools

sysv-rc-conf - wyłączam apache2, sendmail na 2 3 4 5

dpkg-reconfigure exim4-config: internet site, mbox, don’t split conf
  local interfaces: '0.0.0.0.nrportu'
  root and postmaster mail recipient: root?
  (to zapisuje do /etc/exim4/update-exim4.conf.conf)

/etc/exim4/exim4.conf.localmacros:

    # zezwól na relay, jeżeli połączył się z adresu:
    MAIN_RELAY_NETS = x.x.x.x : y.y.y.y

`~/.bashrc`: wypisać ip z SSH_CLIENT

Po każdej konfiguracji: `update-exim4.conf` (nie `conf.conf`! I nie `./`)

`update-exim4.conf && exim -bd -d` - uruchomienie w forgroundzie

## iftop

Network traffic monitoring

## masquerade ##

    internetInterface=ethX
    iptables -F; iptables -t nat -F; iptables -t mangle -F
    iptables -t nat -A POSTROUTING -o $internetInterface -j MASQUERADE
    echo 1 > /proc/sys/net/ipv4/ip_forward

[complex script tldp.org](https://tldp.org/HOWTO/IP-Masquerade-HOWTO/stronger-firewall-examples.html)
[simple howto tldp.org](https://tldp.org/HOWTO/html_single/Masquerading-Simple-HOWTO/)

## mdadm raid ##

    mdadm --detail /dev/md0
    mdadm --assemble /dev/md0 /dev/sdb /dev/sdc
    cat /proc/mdstat
    vi /usr/share/doc/mdadm/README.checkarray
    /usr/share/mdadm/checkarray --all
    cat /sys/block/md0/md/mismatch_cnt

## mount disk from image file ##

source: https://major.io/2010/12/14/mounting-a-raw-partition-file-made-with-dd-or-dd_rescue-in-linux/

    dd if=/dev/sda of=file.img
    file file.img
    fdisk -l file.img
    # 512 * 63 = 32256
    # mount -o ro,loop,offset=32256 harddrive.img /mnt/loop
    # or create a loop device
    losetup --offset 32256 /dev/loop2 harddrive.img
    fsck /dev/loop2

## nmap ##

`nmap -Pn 192.168.16.105 -p22` - port scan, no ping, only port 22

## ps ##

`ps -eo pid,rss,cmd --sort=rss` with memory in KB

## wpa supplicant ##

`scan_ssid=1` for hidden network in network section
