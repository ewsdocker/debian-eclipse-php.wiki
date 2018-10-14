### Bleeding-edge Testing  

The _bleeding-edge_ development tags **edge-photon** and **edge-oxygen** are the next **Docker** tag release(s).  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **9.5.5** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

**ewsdocker/debian-eclipse-php:edge-photon**  
<ul>

**edge-photon** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.5**.

    docker pull ewsdocker/debian-eclipse-php:edge-photon
    docker tag ewsdocker/debian-eclipse-php:edge-photon ewsdocker/debian-eclipse-php:9.5.5-photon
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-php-9.5.5-photon:/root \
               --name=debian-eclipse-php-9.5.5-photon \
           ewsdocker/debian-eclipse-php:9.5.5-photon lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-eclipse-php:edge-photon  

To create and run the container, run **Eclipse Photon Php5.6 (9.5.5)** from the _Programming_ category of any desktop menu, or the following should work from the command-line:

    ~/.local/bin/debian-eclipse-php:9.5.5-photon  

</ul>  

**ewsdocker/debian-eclipse-php:edge-oxygen**  
<ul>

**edge-oxygen** is the development **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.5**.

    docker pull ewsdocker/debian-eclipse-php:edge-oxygen
    docker tag ewsdocker/debian-eclipse-php:edge-oxygen ewsdocker/debian-eclipse-php:9.5.5-oxygen
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-php-9.5.5-oxygen:/root \
               --name=debian-eclipse-php-9.5.5-oxygen \
           ewsdocker/debian-eclipse-php:9.5.5-oxygen lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-eclipse-php:edge-oxygen  

To create and run the container, run **Eclipse Oxygen Php5.6 (9.5.5)** from the _Programming_ category of any desktop menu, or the following should work from the command-line:

    ~/.local/bin/debian-eclipse-php:9.5.5-oxygen  

</ul>  

____  

[Quick Start&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-php/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Php 5.6](https://github.com/ewsdocker/debian-eclipse-php/wiki/Php-5.6)  
