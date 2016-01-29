The installation consists of the following steps:

 * Configure Cisco ATA
 * Configure Raspberry Pi
 * install and configure asterisk
 * install and configure apache2
 * install and configure telewall apps


# Configure Cisco ATA
## Quick installation
You should start with the configuration file `SPA232D_1.4.0.cfg` in the directory `ATA`.

Connect your computer using ethernet with the ATA, use the port `ETHERNET`(yellow). Open the administration page at http://192.168.15.1 and login with the user `admin` and password `admin`.

Navigate to “Administration”, “Config Management”, “Restore Configuration” und upload the file \cmdi{SPA232D_1.4.0.cfg}.

## Manuall installation
There are many settings to configure. If you don't have spare time, you should use the quick installation.

Connect your computer using ethernet with the ATA, use the port `ETHERNET`(yellow). Open the administration page at http://192.168.15.1 and login with the user `admin` and password `admin`.


### Regional settings
Make the following configuration in “Voice”, “Regional”

Miscellaneous: Caller ID Method = `ETSI FSK` (or you can try `ETSI DTMF` alternatively).

### landline (PSTN)
Make the following configuration in “Voice, “PSTN”

IP address of the asterisk SIP server and the login:

- Proxy and Registration: Proxy = 192.168.15.50
- Subscriber Information: User ID =   spa232d-pstn
- Subscriber Information: Password =  spa232d-pstn

Call the IP 192.168.15.50 immediately:
- Dial Plans: Dial Plan 1 = `(S0<:100@192.168.15.50>)`

Outgoing calls from asterisk and line1 don't need a dialplan:
- VoIP-To-PSTN Gateway Setup: VoIP Caller Default DP = none
- VoIP-To-PSTN Gateway Setup: Line 1 VoIP Caller DP = none


For incoming calls the dialplan 1 is used. While connecting to asterisk the call is not picked up ("off hook"). Incoming calls are filtered, the star forces loading the caller id:
- PSTN-To-VoIP Gateway Setup: PSTN Caller Default DP = 1
-	PSTN-To-VoIP Gateway Setup: VoIP Caller ID Pattern = *
- PSTN-To-VoIP Gateway Setup: Off Hook While Calling VoIP = no


Wait 1 second until calling asterisk, in order to ensure that the caller id is loaded.
- PSTN Timer Values: PSTN Answer Delay = 1
PSTN Timer Values : PSTN Ring Thru Delay = 3


Pattern make settings according to your country:
- PSTN Disconnect Detection: Disconnect Tone =  425@-15,425@-15;4(.5/.5/1+2)
- International Settings: FXO Country Setting: Switzerland


### Telephone (Line 1)
Make the following configuration in “Voice, “Line 1”

IP address of the asterisk SIP server and the login:

- Proxy and Registration: Proxy =  `192.168.15.50`
- Subscriber Information: User ID =  `spa232d-line1`
- Subscriber Information: Password =  `spa232d-line1`

Outgoing calls should go to landline, special calls go to asterisk:
-Dial Plan: Dial Plan = (*xx[0-9*\#].<:@192.168.15.50>|xx.<:@gw0>)



### Network settings
Make the following configuration in “Network Setup”


Basic Setup: Network Service : Networking Service = Bridge

Set the time zone:
- Basic Setup: Time Settings: Time Zone =  GMT+01




### Administration
Make the following configuration in “Administration”

In “Management”, “User List” open the user `admin`. Change the password.

In  “Management”, “Web Access Management” activate `remote access`

Remote access allows to configure the ATA over the "INTERNET" port.


### Connect cables
Connect the cables, you can use the ETHERNET Port of the ATA to connect the raspberry pi. The ATA uses DHCP to configure the IP address.


Install Raspbian according to:
https://www.raspberrypi.org/documentation/installation/installing-images/README.md

Connect a monitor, keyboard and network with the Pi and boot it up. Make the following settings on first boot. You can also configure it later with: `sudo raspi-config`


- Expand Filesystem
- Change User Password
- in `Boot Options` select `B1 Console`
& in `Wait for Netwerok at Boot` select `Fast Boot`
& In `9 Advanced Options` activate `SSH`




### static IP address
The ATA should be able to reach asterisk with a static ip IPv4 address.



Edit the file `/etc/network/interfaces` an.



    auto eth0
    allow-hotplug eth0
    iface eth0 inet manual

    # telewall static ip address:
    auto eth0:0
    allow-hotplug eth0:0
    iface eth0:0 inet static
        address 192.168.15.50
        netmask 255.255.255.0



### SSH
You may disconnect your screen and keyboard and work over ssh now.



### Timezone and languages

Run: `sudo dpkg-reconfigure tzdata` and select “Europe”,  “Zurich”.

You may configure more languages with `sudo dpkg-reconfigure locales`.

### Copy the python scripts
Copy the files from the folder `telewall` to `/telewall`.

    sudo mkdir -p /telewall
    sudo chown -R pi:pi /telewall
    sudo cp -r /media/USB-Stick /telewall




### Compile and install asterisk

Upgrade linux: `sudo apt-get update && sudo apt-get upgrade -y && sudo reboot`

**Note**: It is not adviced to install asterisk using the debian package manager, as there are often old versions. Asterisk 13.6 or newer is required.


Download asterisk:

    mkdir -p ~/src/asterisk
    cd ~/src/asterisk
    wget http://downloads.asterisk.org/pub/telephony/asterisk/releases/asterisk-13.6.0.tar.gz
    tar -xvzf asterisk-13.6.0.tar.gz
    cd ~/src/asterisk/asterisk-13.6*

Install dependencies:


    sudo apt-get install build-essential libjansson-dev dahdi-linux libncurses5-dev libssl-dev libxml2-dev libsqlite3-dev sqlite3   uuid-dev vim-nox libnewt-dev python-dev



Compile Asterisk:

    ./configure
    make

You may add more modules with `menuselect`:

    make menuselect


Install asterisk with sample configs:

    sudo make install
    sudo make config
    sudo make samples


Create a user:

sudo adduser --disabled-password --gecos "" asterisk
sudo chown -R asterisk:asterisk  /etc/asterisk/

Load the audio drivers:

    sudo modprobe snd_pcm_oss

Append to the file `/etc/modules` the line:

    snd_pcm_oss

### Smoke Test

You can now test asterisk with:

    sudo service asterisk stop
    sudo /usr/sbin/asterisk -cvvv


### Cronjob
Run `crontab /telewall/etc/crontab`


### Asterisk configuration
Install the telewall asterisk configuration:

    sudo mv /etc/asterisk /tmp/asterisk-default
    sudo ln -s /telewall/etc/asterisk /etc/asterisk

Create the databases:

    sudo touch /var/log/asterisk/master.db
    sudo sqlite3 /var/log/asterisk/master.db < /telewall/db-schema-asterisk.sql


Start asterisk manually to check for errors and then as a service:

    sudo /usr/sbin/asterisk -cvvv
    sudo service asterisk start
