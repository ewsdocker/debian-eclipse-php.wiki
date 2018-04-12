## Quick Start

The information on this page has been tailored to get the **ewsdocker/debian-eclipse-php** container built as simply as possible in order to begin using eclipse quicker.  

____  
### Downloading ewsdocker/debian-eclipse-php (optional)
Although downloading the **ewsdocer/debian-eclipse-php** docker _image_ to the local docker _host_ is not required (it will be loaded automatically on the first run), it can be useful to pre-load the docker _image_ so there is no waiting when the need for the docker _container_ arises.  

    docker pull ewsdocker/debian-eclipse-php

will download the **latest** version to the docker _host_.  The following command

    docker pull ewsdocker/debian-eclipse-php:1.0.2  

will download the **1.0.2** version of the docker _image_.  
____  
### Installing the "Run" scripts
The following command will install the **debian-eclipse-php.run** and **debian-eclipse-php2.run** scripts into the designated **/userbin** folder on the docker host:

    docker run --rm -v ${HOME}/bin:/userbin ewsdocker/debian-eclipse-php /usr/local/bin/setup

After the above command completes, the "run" scripts will be found in the user's **~/bin** directory.  
____  
### About the X11 Server / GUI Stack
The **ewsdocker/debian-eclipse-php** image is build on the **EarthWalkSoftware/debian-base-gui** docker image, which provides the **X11-Server** stack and several **GUI** system elements.  The **X11-Server** stack configuration is configured in the _docker run_ command as follows:

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

Since these options are the same for all containers, they should probably be the first options in every docker run command.
____  
#### debian-eclipse-php.run  

If the /userbin assignment is to use ${HOME}/bin, as shown in the example above, the debian-eclipse-php.run script can be started with  

    ~/bin/debian-eclips-php.run

The script is a sample and should be modified for personal use.

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/.config/eclipse:/root \
               -v ${HOME}/docker:/workspace \
               -v /media/dev-2018/git:/source \
               --name=debian-eclipse-php \
           ewsdocker/debian-eclipse-php:latest  

____  
#### debian-eclipse-php2.run   
    docker run -e DISPLAY=unix${DISPLAY} \
               -v /etc/localtime:/etc/localtime:ro \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v ${HOME}/.config/eclipse:/root \
               -v /media/dev-2018/docker:/workspace \
               -v /media/sf_Software:/source \
               --name=debian-eclipse-php \
            ewsdocker/debian-eclipse-php:latest  

____  
