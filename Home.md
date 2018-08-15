### ewsdocker/debian-eclipse-php:9.5.1

**Eclipse Oxygen/Photon PDT (Php Development) with Php 5.6 in a Debian 9.5 image.**  

Now with support for
+ **Eclipse Photon R** 
+ **Eclipse Oxygen 3a**  

____  

<table>
  <tr>
    <th colspan="3">NOTE</th>
  </tr>
  <tr>
    <td colspan="3"><b>ewsdocker/debian-eclipse-php</b> is designed to be used on a Linux system configured to support <b>Docker</b> <i>user namespace</i>s.<br><br>  
    <b>Refer to <a href="https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNS-Overview">ewsdocker Containers and Docker User Namespaces</a></b> for an overview and information about running on a host without <b>Docker</b> <i>user namespace</i>s.
    &nbsp;&nbsp;</td>
  </tr>
</table>  

____  

**Continue to [Quick Start](https://github.com/ewsdocker/debian-eclipse-php/wiki/QuickStart)** to install, customize and run **ewsdocker/debian-eclipse-php** !
____  
**About the size of the image**  

The main design specifications of the <b>ewsdocker</b> desktop application images are:  
<ol>
 <li>Provide the same desktop experience as the user would have on a full application installation on a host desktop (including desktop menu interface, audio, video, multimedia, ...);</li>
 <li>Install the latest release directly from the software vendor's repository, or a certified mirror, reducing dependencies on host operating system implementations of the application;</li>
 <li>Leverage <b>Docker</b> container capabilities to 
 <ol type="a">
  <li>provide isolation of the <b>Docker</b> container applications from the <b>Docker</b> host;</li>
 <li>provide persistence of application settings between <b>docker run</b> commands, and between future releases, allowing fast container deletion and re-creation; and</li><li>quickly perform container replications, container updates, and recovery from software malfunction/corruption.</li></ol></ol>

Most of the <b>ewsdocker</b> desktop application images are based on the latest <b>Debian</b> docker image, since fewer problems have been encountered when implementing the desktop applications on that platform.  
<br>
Obviously, these <b>Docker</b> images tend to be rather large compared to most <b>Docker</b> images. It may take a bit longer to download, but the convenience of having the application in a <b>docker image</b> is worth the small, (usually) one time investment in download time.

____  

**Continue to [Quick Start](https://github.com/ewsdocker/debian-eclipse-php/wiki/QuickStart)** to install, customize and run **ewsdocker/debian-eclipse-php** !  

____  
**Current Release Versions.** 
 
<ul>
<table border=1>
  <thead>
    <tr>
      <th>Docker Tag</th>
      <th>Git Branch</th>
      <th>Git Tag</th>
      <th>Eclipse IDE</th>
    </tr>
  </thead>
  <tbody>
    <tr><th colspan=4>&nbsp;&nbsp;</th></tr>
    <tr>
      <th><b>photon-edge</b></th>
      <th><b>photon</b></th>
      <th>9.5.2</th>
      <th>Photon R</th>
    </tr>
    <tr>
      <th><b>photon-9.5.1</b></th>
      <th><b>photon</b></th>
      <th>9.5.1</th>
      <th>Photon R</th>
    </tr>
    <tr>
      <th><b>photon-9.5.0</b></th>
      <th><b>photon</b></th>
      <th>9.5.0</th>
      <th>Photon R</th>
    </tr>
    <tr><th colspan=4>&nbsp;&nbsp;</th></tr>
    <tr>
      <th><b>oxygen-edge</b></th>
      <th><b>oxygen</b></th>
      <th>9.5.2</th>
      <th>Oxygen 3a</th>
    </tr>
    <tr>
      <th><b>oxygen-9.5.1</b></th>
      <th><b>oxygen</b></th>
      <th>9.5.1</th>
      <th>Oxygen 3a</th>
    </tr>
    <tr>
      <th><b>oxygen-9.5.0</b></th>
      <th><b>oxygen</b></th>
      <th>9.5.0</th>
      <th>Oxygen 3a</th>
    </tr>
    <tr><th colspan=4>&nbsp;</th></tr>
    <tr>
      <th><b>1.1.10</b></th>
      <th><b>master</b></th>
      <th>1.1.10</th>
      <th>Oxygen 3a</th>
    </tr>
  </tbody>
</table>  
</ul>  

____  

**Find out more about Docker Tags on the [Docker Tags](https://github.com/ewsdocker/debian-eclipse-php/wiki/DockerTags) Wiki page** !

____  

[NEXT&nbsp;&nbsp;==>  Quick Start](https://github.com/ewsdocker/debian-eclipse-php/wiki/QuickStart)  
