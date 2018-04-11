## Eclipse for Php

### Eclipse-Oxygen
The eclipse-php-oxygen release is loaded and installed from the eclipse repository (mirror):

    cd /usr/local/share
    wget -q http://mirror.csclub.uwaterloo.ca/eclipse/technology/epp/downloads/release/oxygen/$(lsb_release -sc)/eclipse-php-oxygen-$(lsb_release -sc)-linux-gtk-x86_64.tar.gz 
    tar -xvf eclipse-php-oxygen-$(lsb_release -sc)-linux-gtk-x86_64.tar.gz 
    ln -s /usr/local/share/${ECLIPSE_DIR}/eclipse /usr/local/bin/eclipse 
