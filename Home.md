Welcome to the TvDisplay wiki! Raspberry Pi 1

1. Installation de OSMC (pour avoir une base de Debian)
    1. ne pas oublier l'adresse IP du serveur 192.168.2.250
    * username = osmc
    * password = osmc

2. installer Python et Home assistant
    * sudo apt-get install python3 python3-venv python3-pip
    * python3 -m pip install wheel
    * sudo apt-get install python3-setuptools
    * sudo pip3 install --upgrade setuptools
    * sudo pip3 install homeassistant
    * sudo reboot

3. AutoStart
    * sudo nano -w /etc/systemd/system/home-assistant@osmc.service
     
```
     [Unit]
     Description=Home Assistant
     After=network-online.target

     [Service]
     Type=simple
     User=%i
     ExecStart=/home/osmc/.local/bin/hass

     [Install]
     WantedBy=multi-user.target 
```

  * sudo systemctl --system daemon-reload
  * sudo systemctl enable home-assistant@osmc
  * sudo systemctl start home-assistant@osmc

4. Installer Mosquitto
  * sudo apt-get install mosquitto

5. Changer la Config de Home-Assistant
    * configuration.yaml

6. Partage de Kodi pour lire Video
  * Sur Osmc aller dans les services et installer Samba
  * \\192.168.2.250\osmc\

7. Auto-Play Kodi
  * nano .kodi/userdata/autoexec.py
  * copier fichier [autoexec.py]
  * sudo chmod 777 .kodi/userdata/autoexec.py

