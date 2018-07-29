### Docker Tags  

The following table shows the relationship between the **Git Branch** name,  **Release Label** name, **Docker Tag** name, **Git Version**, **Eclipse IDE** version, **debian** version, and **php** version:  

<table>
  <thead>
    <tr>
      <th>Branch</th>
      <th>Label</th>
      <th>Tag</th>
      <th>Version</th>
      <th>Eclipse</th>
      <th>debian</th>
      <th>php</th>
    </tr>
  </thead>
  <tbody>
    <tr><th colspan=7>&nbsp;&nbsp;</th></tr>
    <tr>
      <td><b>photon</b></td>
      <td>photon-edge</td>
      <td>photon-edge</td>
      <td>9.5.0</td>
      <td>Photon R</td>
      <td>9.5</td>
      <td>5.6</td>
    </tr>
    <tr><th colspan=7>&nbsp;&nbsp;</th></tr>
    <tr>
      <td><b>oxygen</b></td>
      <td><b>latest</b></td>
      <td>latest</td>
      <td>9.5.0</td>
      <td>Oxygen 3a</td>
      <td>9.5</td>
      <td>5.6</td>
    </tr>
    <tr>
      <td><b>oxygen</b></td>
      <td>oxygen-9.5.0</td>
      <td>oxygen-9.5.0</td>
      <td>9.5.0</td>
      <td>Oxygen 3a</td>
      <td>9.5</td>
      <td>5.6</td>
    </tr>
    <tr><th colspan=7>&nbsp;&nbsp;</th></tr>
    <tr>
      <td><b>master</b></td>
      <td>1.1.10</td>
      <td>1.1.10</td>
      <td>1.1.10</td>
      <td>Oxygen 3a</td>
      <td>9.4</td>
      <td>5.6</td>
    </tr>
    <tr><th colspan=7>&nbsp;</th></tr>
  </tbody>
</table>  

____  

**NOTE:**
<ul>
The <b>Master</b> branch is at <i>end-of-life</i>.  The <b>ewsdocker/debian-eclipse-php:1.1.10</b> (<i>Oxygen 3a</i>) release will no longer receive new features, and will be supported as a maintenance release.  Updates will only be released for fixes to existing structure and features  These will be released as "dash" releases (<b>-1</b>, <b>-2</b>, ...) to the <b>ewsdocker/debian-eclipse-php:1.1.10</b> final release.  
<br><br>
The reason for doing this is to split the development into multiple branches, initially to allow support for both the <b>Oxygen</b> and <b>Photon</b> Eclipse IDE releases. This change makes it easier to support future branching.
</ul>  

____  
[Command Line Interface&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-php/wiki/CommandLineInterface)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Home](https://github.com/ewsdocker/debian-eclipse-php/wiki)  

