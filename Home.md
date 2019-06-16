OSMC with tvheadend and oscam for PVU

Step 1 . instal OSMC

Step 2. Log using osmc user and osmc password

Step 3. Install dependecies
```
sudo apt install gettext
sudo apt-get install libssl-dev
sudo apt install cmake
sudo apt install build-essential git pkg-config libssl-dev bzip2 wget libavahi-client-dev zlib1g-dev libavcodec-dev libavutil-dev libavformat-dev libswscale-dev libavresample-dev gettext cmake libiconv-hook-dev liburiparser-dev debhelper libcurl4-gnutls-dev python-minimal
sudo apt-get install libpcre3-dev
sudo apt install dvb-apps libva-dev libva-drm1 libva-x11-1
```


Step 4. Compile Tvheadnend
```
mkdir soft
cd soft
git clone https://github.com/tvheadend/tvheadend 
cd tvheadend
git checkout v4.3
./configure
sudo AUTOBUILD_CONFIGURE_EXTRA=--disable-libx265\ --disable-pie\ --disable-libvpx  ./Autobuild.sh
```

Go to .. and look for package package, install with the following line:
```
cd ..
sudo dpkg -i tvheadend_4.3_armhf.deb
```

Compile/Install OSCAM-EMU
```
mkdir oscam
cd oscam
git clone https://github.com/oscam-emu/oscam-patched
cd oscam-patched
git checkout oscam11505-emu791
cd Distribution
mv oscam-1.20_svn11505-791-arm-linux-gnueabihf ./oscam
sudo cp ./oscam /usr/local/bin/oscam
```
Create Deamon at run boot
```
sudo apt-get install vim
sudo vim /etc/init.d/oscam
```
Insert the following code
Chang3 DAEMON OPTS under -c the pertinent directory
```
#!/bin/sh
### BEGIN INIT INFO
# Provides: oscam
# Required-Start: $local_fs $network $remote_fs
# Required-Stop: $local_fs $network $remote_fs
# Default-Start:  2 3 4 5
# Default-Stop: 0 1 6
# Short-Description: start and stop service oscam
# Description: oscam
### END INIT INFO

DAEMON=/usr/local/bin/oscam
PIDFILE=/var/run/oscam.pid
DAEMON_OPTS="-p 4096 -r 2 -B ${PIDFILE} -c /home/osmc/oscam -t /tmp/.oscam"

test -x ${DAEMON} || exit 0

. /lib/lsb/init-functions

case "$1" in
  start)
    log_daemon_msg "Starting OScam..."
    /sbin/start-stop-daemon --start --quiet --background --name oscam --exec ${DAEMON} -- ${DAEMON_OPTS}
    log_end_msg $?
    ;;
  stop)
    log_daemon_msg "Stopping OScam..."
    /sbin/start-stop-daemon -R 5 --stop --name oscam --exec ${DAEMON}
    log_end_msg $?
    ;;
  restart)
    $0 stop
    $0 start
    ;;
  force-reload)
    $0 stop
    /bin/kill -9 `pidof oscam`
    /usr/bin/killall -9 oscam
    $0 start
    ;;
  *)
    echo "Usage: /etc/init.d/oscam {start|stop|restart|force-reload}"
    exit 1
    ;;
esac
```
Create oscam config directory
```
mkdir /home/osmc/oscam
```
To “enable” the script and the starting up of oscam on reboot, use the following commands on Ubuntu/Debian:
```
sudo chmod +x /etc/init.d/oscam
sudo update-rc.d oscam defaults
```
To force detect service
```
sudo systemctl daemon-reload
sudo systemctl enable oscam
sudo systemctl start oscam
```

Enter Tvheadend http://192.168.1.91:9981
```
Configuration/General/Base:User interfase level: Expert
(Cas) Menu should appear
```
