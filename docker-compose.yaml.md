```
version: '2'
services:
  portainer:
    image: portainer/portainer
    container_name: Portainer
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /home/osmc/docker/portainer:/data portainer/portainer
    ports:
      - "9000:9000"

  mqtt:
    image: eclipse-mosquitto
    container_name: Mosquitto
    restart: unless-stopped
    volumes:
      - /home/osmc/docker/mosquitto/config:/mosquitto/config
      - /home/osmc/docker/mosquitto/log:/mosquitto/log
      - /home/osmc/docker/mosquitto/data:/mosquitto/data
    ports:
      - "1883:1883"
      - "9001:9001"

  homeassistant:
    image: homeassistant/home-assistant
    container_name: Home-Assistant
    restart: always
    volumes:
      - /home/osmc/docker/hass/config:/config
      - /etc/localtime:/etc/localtime:ro
    network_mode: host
```