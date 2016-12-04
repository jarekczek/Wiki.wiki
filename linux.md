
##świeżo po instalacji debiana##

recovery: /etc/sudoers: jarek ALL=(ALL) ALL
sudo apt-get update

/etc/apt/sources.list
deb http://ftp.pl.debian.org/debian squeeze main contrib non-free
deb-src http://ftp.pl.debian.org/debian squeeze main contrib non-free

potrzebne pakiety:
sudo apt-get install dnsutils screen smbfs sysv-rc-conf cifs-utils p7zip-full unrar
developerka:
gcc
graficzne:
gnome-commander

##zbar##
sudo apt-get install libmagickwand-dev
sudo apt-get install xmlto
./configure --without-gtk --without-qt --without-python

##pbntools##
sudo apt-get remove libgcj10
sudo apt-get install sun-java6-jre gawk curl

##vi##

- `u` undo
- `/searchterm`
- `:s/what/replacement/` (`n` - next, `N` - previous)
- `:%s/what/replacement/gc` (`g` for global, `c` for confirm)

##cups lexmarkz600##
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

##exim4##

dkpg-reconfigure exim4-config

/etc/exim4: update-exim4.conf.conf passwd.client

smarthost działa tylko na swojej domenie, czyli można tylko wysyłać do niego samego

##wakeonlan##

do crona dopisać: 
@reboot root /usr/bin/ethtool -s eth0 wol g

##SVN##

    svn create katalog
    vi katalog/conf/svnserve.conf - anon-access=write
     svnserve -d --foreground -r .

##bonsoft.nazwa.pl##

apt-get install sysv-rc-conf exim4 mutt apt-file dnsutils

sysv-rc-conf - wyłączam apache2, sendmail na 2 3 4 5

dpkg-reconfigure exim4-config: internet site, mbox, don’t split conf
  (to zapisuje do /etc/exim4/update-exim4.conf.conf)

/etc/exim4/exim4.conf.localmacros:

    # zezwól na relay, jeżeli połączył się z adresu:
    MAIN_RELAY_NETS = x.x.x.x : y.y.y.y

Po każdej konfiguracji: `update-exim4.conf` (nie `conf.conf`! I nie `./`)

`update-exim4.conf && exim -bd -d` - uruchomienie w forgroundzie

##mdadm raid##

`mdadm --detail /dev/md0`