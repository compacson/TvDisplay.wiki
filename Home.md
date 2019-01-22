Welcome to the TvDisplay wiki! Raspberry Pi 1

1. Installation de OSMC (pour avoir une base de Debian)
    1. ne pas oublier l'adresse IP du serveur 192.168.2.250
    * username = osmc
    * password = osmc

2. installer Docker et Docker-Compose
    * sudo apt-get docker
    * sudo apt-get docker-compose
    * sudo reboot

3. AutoStart
  * creer le service docker-compose.service
[docker-compose.service](docker-compose.service)
  * sudo systemctl enable docker-compose-app

4. Installer hass/mosquitto ...
  * nano docker-compose.yaml  
[docker-compose.yaml](docker-compose.yaml)

5. Changer la Config de Home-Assistant
    * nano /home/osmc/docker/hass/configuration.yaml  
[configuration.yaml](configuration.yaml)

6. Partage de Kodi pour lire Video
  * Sur Osmc aller dans les services et installer Samba
  * \\192.168.2.250\osmc\

7. Auto-Play Kodi
  * nano .kodi/userdata/autoexec.py
  * copier fichier [autoexec.py](autoexec.py)
  * sudo chmod 777 .kodi/userdata/autoexec.py

