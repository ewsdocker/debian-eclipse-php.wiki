## Quick Start

The information on this page has been designed to get the **ewsdocker/debian-eclipse-php** container built as quickly as possible.  

Support is provided for **Eclipse IDE Photon** and **Eclipse IDE Oxygen** with [PHP Development Tools (PDT)](https://www.eclipse.org/pdt/) in a <b>Docker</b> container.

____  

### What's new or changed in this version?  
Version notes are available on the [ewsdocker wiki](https://github.com/ewsdocker/ewsdocker.github.io/wiki) at [notes-debian-eclipse-php](https://github.com/ewsdocker/ewsdocker.github.io/wiki/notes-debian-eclipse-php).  

____  

### About the versions.  

**Eclipse IDE Photon**  

<table border=1>  
  <tbody>  
    <tr>  
      <th width="20%">&nbsp;9.5.4-photon&nbsp;</th>
      <td>
        <ul>
          <li>base <b>debian-eclipse-php</b> version for the <b>Eclipse IDE Photon</b> version.</li>
        </ul>
      </td>  
    </tr>  
    <tr>  
      <th>&nbsp;9.5.4&nbsp;</th>
      <td><ul>
          <li>Alias for <b>9.5.4-photon</b>.</li>
        </ul>
      </td>  
    </tr>  
    <tr>  
      <th>&nbsp;photon&nbsp;</th>
      <td><ul>
          <li>Alias for <b>9.5.4-photon</b>.</li>
        </ul>
      </td>  
    </tr>  
    <tr>  
      <th>&nbsp;latest&nbsp;</th>
      <td><ul>
          <li>Alias for <b>9.5.4-photon</b>.</li>
          <li>The <b>latest</b> tag can be dropped when refering to the container<br>(e.g. - <b>docker pull</b>, <b>docker run</b>, etc.).</li>  
        </ul>
      </td>  
    </tr>  
    <tr>  
      <th>&nbsp;edge-photon&nbsp;</th>
      <td><ul>
          <li>Alias for <b>9.5.5-photon</b>.</li>
          <li>The <b>edge-photon</b> tag is the <b>Docker</b> version for the <b>GitHub</b> 9.5.5 version.</li>  
        </ul>
      </td>  
    </tr>  
    <tr>  
      <th>&nbsp;edge&nbsp;</th>
      <td><ul>
          <li>Alias for <b>9.5.5-photon</b>.</li>
          <li>The <b>edge</b> tag is the <b>Docker</b> version for the <b>GitHub</b> 9.5.5 version.</li>  
        </ul>
      </td>  
    </tr>  
  </tbody>  
</table>  
<br>  

**Eclipse IDE Oxygen**  

<table border=1>  
  <tbody>  
    <tr>  
      <th width="20%">&nbsp;9.5.4-oxygen&nbsp;</th>
      <td>
        <ul>
          <li>base <b>debian-eclipse-php</b> version for the <b>Eclipse IDE Oxygen</b> version.</li>
        </ul>
      </td>  
    </tr>  
    <tr>  
      <th>&nbsp;oxygen&nbsp;</th>
      <td>
        <ul>
          <li>Alias for <b>9.5.4-oxygen</b>.</li>
        </ul>
      </td>  
    </tr>  
    <tr>  
      <th>&nbsp;edge-oxygen&nbsp;</th>
      <td><ul>
          <li>Alias for <b>9.5.5-oxygen</b>.</li>
          <li>The <b>Docker</b> <i>edge-oxygen</i> tag is the same as the <b>GitHub</b> <i>Oxygen</i> branch, <i>9.5.5 <b>development</b></i> tag.</li>  
        </ul>
      </td>  
    </tr>  
  </tbody>  
</table>  
<br>  

____  

### Installing ewsdocker/debian-eclipse-php  

The following scripts will download the selected **ewsdocker/debian-eclipse-php** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

Select the version to be installed from the examples below, copy and paste to the **Docker** _host_ console, and the desired version will be downloaded and automatically installed.

#### Photon  

<dl>
 <dt>ewsdocker/debian-eclipse-php:latest</dt><dd>
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -e LMSBUILD_VERSION="latest" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-php-latest:/root \
               --name=debian-eclipse-php-latest \
           ewsdocker/debian-eclipse-php lms-setup  

  </dd>
 </dt>

 <dt>ewsdocker/debian-eclipse-php:photon</dt><dd>
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -e LMSBUILD_VERSION="photon" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-php-photon:/root \
               --name=debian-eclipse-php-photon \
           ewsdocker/debian-eclipse-php:photon lms-setup  

  </dd>
 </dt>

 <dt>ewsdocker/debian-eclipse-php:9.5.4</dt><dd>
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -e LMSBUILD_VERSION="9.5.4" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-php-9.5.4:/root \
               --name=debian-eclipse-php-9.5.4 \
           ewsdocker/debian-eclipse-php:9.5.4 lms-setup  

  </dd>
 </dt>

 <dt>ewsdocker/debian-eclipse-php:9.5.4-photon</dt><dd>
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-php-9.5.4-photon:/root \
               --name=debian-eclipse-php-9.5.4-photon \
           ewsdocker/debian-eclipse-php:9.5.4-photon lms-setup  

  </dd>
 </dt>
</dl>

#### Oxygen  

<dl>
 <dt>ewsdocker/debian-eclipse-php:oxygen</dt><dd>
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -e LMSBUILD_VERSION="oxygen" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-php-oxygen:/root \
               --name=debian-eclipse-php-oxygen \
           ewsdocker/debian-eclipse-php:oxygen lms-setup  

  </dd>
 </dt>

 <dt>ewsdocker/debian-eclipse-php:9.5.4-oxygen</dt><dd>
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-eclipse-php-9.5.4-oxygen:/root \
               --name=debian-eclipse-php-9.5.4-oxygen \
           ewsdocker/debian-eclipse-php:9.5.4-oxygen lms-setup  

  </dd>
 </dt>

</dl>

Assuming the values shown above, the following table shows the mapping of the <i>docker host directories</i> to the corresponding <i>container volumes</i>:

<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Docker Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <th>/userbin</th>
   <td>~/bin</td>
  </tr>
  <tr>
   <th>/usrlocal</th>
   <td>~/.local</td>
  </tr>
  <tr>
   <th>/conf</th>
   <td>~/.config/docker</td>
  </tr>
  <tr>
   <th>/root<br>&nbsp;<br>&nbsp;</th>
   <td>~/.config/docker/debian-eclipse-php-9.5.4-photon or<br>
       ~/.config/docker/debian-eclipse-php-9.5.4-oxygen</td>
  </tr>
 </tbody>
</table>
</ul>
The following table shows the setting of container value(s):  
<ul>
<table border=1>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <th>&nbsp;LMS_BASE&nbsp;</th>
   <td>set to same value as /usrlocal<br>&nbsp;&nbsp;(used only for <b>lms-setup</b>)</td>
  </tr>
  <tr>
   <th>&nbsp;LMSBUILD_VERSION&nbsp;</th>
   <td>OPTIONAL<br>
   set to the <b>tag</b> (i.e. - version) for custom tag names</td>
  </tr>
 </tbody>
</table>
</ul>  

____  

### Running the installed scripts

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:
<ol>
 <li>the executable scripts have been copied to <b>~/bin</b>;</li>
 <li>the application desktop file(s) have been copied to <b>~/.local/share/applications</b>, and are availablie in any <i>task bar</i> menu;</li>
 <li>the associated <b>debian-eclipse-php-"version"-"branch"</b> executable script (shown below) will be found in <b>~/.local/bin</b>, and <i>should</i> be customized with proper local volume names;</li>
</ol> 

____  

#### Photon

<dl>
 <dt>ewsdocker/debian-eclipse-php:9.5.4-photon</dt><dd>
  
    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/source:/source \
               -v ${HOME}/workspace:/workspace \
               -v ${HOME}/git/ewsdocker:/project \
               -v ${HOME}/.config/docker/debian-eclipse-php-9.5.4-photon:/root \
               --name=debian-eclipse-php-9.5.4-photon \
          ewsdocker/debian-eclipse-php:9.5.4-photon  

  </dd>
 </dt>

 <dt>ewsdocker/debian-eclipse-php:9.5.4</dt><dd>
  
    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/source:/source \
               -v ${HOME}/workspace:/workspace \
               -v ${HOME}/git/ewsdocker:/project \
               -v ${HOME}/.config/docker/debian-eclipse-php-9.5.4-photon:/root \
               --name=debian-eclipse-php-9.5.4-photon \
          ewsdocker/debian-eclipse-php:9.5.4-photon  

  </dd>
 </dt>

 <dt>ewsdocker/debian-eclipse-php:9.5.4-photon</dt><dd>
  
    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/source:/source \
               -v ${HOME}/workspace:/workspace \
               -v ${HOME}/git/ewsdocker:/project \
               -v ${HOME}/.config/docker/debian-eclipse-php-9.5.4-photon:/root \
               --name=debian-eclipse-php-9.5.4-photon \
          ewsdocker/debian-eclipse-php:9.5.4-photon  

  </dd>
 </dt>
</dl>

#### Oxygen  

<dl>
 <dt>ewsdocker/debian-eclipse-php:9.5.4-oxygen</dt><dd>
  
    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/source:/source \
               -v ${HOME}/workspace:/workspace \
               -v ${HOME}/git/ewsdocker:/project \
               -v ${HOME}/.config/docker/debian-eclipse-php-9.5.4-oxygen:/root \
               --name=debian-eclipse-php-9.5.4-oxygen \
           ewsdocker/debian-eclipse-php:9.5.4-oxygen  

  </dd>
 </dt>
</dl>

____  
<a name="mapping"></a>  

**Mapping docker host resources to the docker container**  

The following is a list of exposed volumes and the intended use.  

Be aware that any **Docker host directory** or **Docker volume** can be mapped to an arbitrary **Docker container directory** in the **docker run** command... this can have disasterous results if mapping overlays a container system directory.  

If a listed **Docker container** volume is not provided, it will default to an internal **Docker container** directory, and will not be persisted between <b>docker run</b> commands.  

<ul>
<table border=1>
 <tbody>
  <tr>
    <td><b>/workspace</b></td>
    <td>
      Maps the <b>/workspace</b> directory on the docker <i>container</i> to the user-defined <b>workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/workspace:/workspace</b>
      <br><br>
      will map the <b>/workspace</b> directory on the docker <i>container</i> to the user's <b>~/workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td ><b>/userbin</b></td>
    <td>
      Maps the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/bin:/userbin</b>
      <br><br>
      will map the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td ><b>/library</b></td>
    <td>
      A user-defined directory that maps the <b>/library</b> directory on the docker <i>container</i> to a directory on the docker <i>host<i>.
      <br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v /usr/local/share/library:/library</b>
      <br><br>
      will map the <b>/library</b> directory on the docker <i>container</i> to the <b>/usr/local/share/library</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td ><b>/source</b></td>
    <td>
      A user-defined directory that maps the <b>/source</b> directory on the docker <i>container</i> to a directory on the docker <i>host</i>.<br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v /media/dev-2018/ewsdocker:/source</b>
      <br><br>
      will map the <b>/source</b> dirctory on the docker <i>container</i> to the <b>/media/dev-2018/ewsdocker</b> directory on the docker <i>host</i>.
    </td>
  </tr>
 </tbody>
</table>  
</ul>  

____  
**Persistence**  

In order to persist the Eclipse application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    -v ${HOME}/.config/docker/debian-eclipse-php-"version"-"branch":/root  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/docker/debian-eclipse-php-"version"-"branch"** docker _host_ directory to the **/root** directory in the docker _container_.  
____  
**Timestamps**  

It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    -v /etc/localtime:/etc/localtime:ro  

____  
**About the X11 Server / GUI Stack**  

The **ewsdocker/debian-eclipse-php** image is built on the [ewsdocker/debian-openjre](https://github.com/ewsdocker/debian-openjre/wiki) docker image, which is built on the [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki) docker image. These two docker images provide the **X11-Server** stack and several **GUI** system elements.  The **X11-Server** stack is configured in the _docker run_ command as follows:

    docker run -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-php/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Edge Testing](https://github.com/ewsdocker/debian-eclipse-php/wiki/EdgeTesting)  
