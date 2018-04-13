## Command Line Interface
From time-to-time there will be a reason that a command-line interface is required.  Perhaps to add a new Php module, install/maintain a library, or maybe to test a Php script outside of the Eclipse environment.

To do this, start (or restart) the **ewsdocker/debian-eclipse-php** container.  After the GUI interface is presented, return to the docker _host_ console (where the container was started) and enter the following docker _exec_ command:  

    docker exec -it debian-eclipse-php /bin/bash  

When the startup has completed, a command prompt (**#**) will be presented.  The default user is **root**, and the default directory will be **/root** (which may have been re-mapped to a docker _host_ folder by the docker _run_ command).

To exit the command-line interface, type **exit** at the command prompt.  
