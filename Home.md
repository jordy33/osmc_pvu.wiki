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

Enter Tvheadend http://192.168.1.91:9981
```
Configuration/General/Base:User interfase level: Expert
(Cas) Menu should appear
```
