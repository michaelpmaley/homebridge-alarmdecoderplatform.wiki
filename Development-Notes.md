This is secton is to capture most of my internal development notes.

1. AD2Pi, v0.8.0-0-g6755b7e, DHCP reservation

2. Raspberry Pi 3, Kingston microSD card, Raspbian Stretch Lite, DHCP reservation

3. Install Homebridge 
   $ sudo apt-get install git make  
   $ curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -  
   $ sudo apt-get install -y nodejs  
   $ sudo apt-get install libavahi-compat-libdnssd-dev  
   https://docs.npmjs.com/getting-started/fixing-npm-permissions  (Option 2)  make npm global folder accessible without sudo problems  
   $ npm config get prefix      (=> /usr)  
   $ sudo mkdir /opt/npm-global  
   $ sudo chown -R pi:pi /opt/npm-global  
   $ npm config set prefix '/opt/npm-global'  
   $ vi ~/.profile (add the following at the bottom)  
      export PATH=/opt/npm-global/bin:$PATH  
   $ source ~/.profile  
   $ npm install -g homebridge  

4. Install plugin  
   [Initial development on the Mac] N/A  
   [Subsequent development on the Pi] Uploaded files to /opt/homebridge-alarmdecoderplatform then cd /opt/homebridge-alarmdecoderplatform && npm install -g  
   npm install -g git+https://github.com/michaelpmaley/homebridge-alarmdecoderplatform.git#master  

5. Run manually (kind of necessary the first time in order to get the barcode for the Home app)  
   [Initial development on the Mac] /usr/local/bin/homebridge -D -U ~/Temp/HomeAutomation/homebridge -P ~/Temp/HomeAutomation/homebridge-alarmdecoderplatform/  
   [Subsequent development on the Pi] /opt/npm-global/bin/homebridge -D -U /opt/homebridge  
   $ homebridge -U /opt/homebridge  

6. Run as a service  
   $ sudo nano /etc/default/homebridge  
   \# Defaults / Configuration options for homebridge  
   \# The following settings tells homebridge where to find the config.json file and where to persist the data (i.e. pairing and others)  
   HOMEBRIDGE_OPTS=-U /opt/homebridge  
      
   \# If you uncomment the following line, homebridge will log more  
   \# You can display this via systemd's journalctl: journalctl -f -u homebridge  
   \# DEBUG=*  

   $ sudo nano /etc/systemd/system/homebridge.service  
   [Unit]  
   Description=Node.js HomeKit Server  
   After=syslog.target network-online.target  
  
   [Service]  
   Type=simple  
   User=pi  
   EnvironmentFile=/etc/default/homebridge  
   ExecStart=/opt/npm-global/bin/homebridge $HOMEBRIDGE_OPTS  
   Restart=on-failure  
   RestartSec=10  
   KillMode=process  
  
   [Install]  
   WantedBy=multi-user.target  

   $ sudo chmod -R 0777 /opt/homebridge  
   $ sudo systemctl daemon-reload  
   $ sudo systemctl enable homebridge  
   $ sudo systemctl start homebridge  

   NOTE: I tried to get the service to run as user "homebridge" but wasn't able to chown /opt/homebridge.  

7. Resetting due to a breaking change:  
   **IMPORTANT** This will kill all Homebridge accessories and all Home app automations  
   $ sudo systemctl stop homebridge  
   update files  
   $ rm -rf /opt/homebridge/accessories  
   $ rm -rf /opt/homebridge/persist  
   delete Home app accessories  
   $ homebridge -U /opt/homebridge  
   readd Home app accessories via scan (never could get code to work)  
   ctrl-C homebridge  
   $ sudo systemctl start homebridge  