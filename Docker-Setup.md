Directions here to use a docker container to play Forge:

# FORGE-DESKTOP-SNAPSHOT
 
First clone dockerized-forge-desktop-SNAPSHOT or download as a zip and extract it in a chosen location
```
- git clone https://github.com/xanxer6rB/dockerized-forge-desktop-SNAPSHOT
```

# To create the image run:
```
- bash build_image_start_container.sh
```
And select number 1 to build image from Dockerfile.

# To start container run:
```
- bash build_image_start_container.sh 
```

And select number 2 to spin up a container or 3 to run container in detached mode. 
  
# To Access container
After the container is running, access container at localhost:3002 in your web browser.
After accessing the container in your browser using sudo run:
```
  - bash setup_forge_desktop.sh
```

# To play forge-desktop-SNAPSHOT or forge-adventure mode run:
```
 - bash forge_game_selector.sh
```

# FORGE DEV ENVIRONMENT:
Dockerized apps for a forge development environment
  - intellij-ce
  - Magic Set Editor 2 - Advanced
  - Tiled - Map Editor

# To run a containerized forge development environment you can clone or download the zip from:
```
  - git clone https://github.com/xanxer6rB/forge-dev-env-app.git
```

You will also need to download intellij-ce from their website and store it in the intellij-ce folder with the Dockerfile.

To build images or start containers run:
  - bash app_build.sh
    
It will give a list of options to either:
  - Build a docker image for Intellij-ce, Magic Set Editor 2 - Advanced, or Tiled - Map Editor
  - Start a container from one of the built images
  - Build images and start containers using docker-compose

Access containers through browser with each port:
  - Intellij-ce:                   localhost:3003
  - Magic Set Editor 2 - Advanced: localhost:3004
  - Tiled - Map Editor:            localhost:3005


TODO: figure out a way to set up intellij-ce with forge defaults after container is setup.