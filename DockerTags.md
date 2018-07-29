#### Docker Tags  

The following table shows the relationship between the **release label** name,  ** git branch** name, **docker tag** name, **eclipse** version, **debian** version, and **php** version:  

<table>
  <thead>
    <tr>
      <th>Branch</th>
      <th>Label</th>
      <th>Tag</th>
      <th>Version</th>
      <th>Eclipse</th>
      <th>debian</th>
    </tr>
  </thead>
  <tbody>
    <tr><th colspan=6>&nbsp;&nbsp;</th></tr>
    <tr>
      <td><b>photon</b></td>
      <td>photon-9.5.0</td>
      <td>photon-9.5.0</td>
      <td>9.5.0</td>
      <td>Photon-R</td>
      <td>9.5</td>
    </tr>
    <tr><th colspan=6>&nbsp;&nbsp;</th></tr>
    <tr>
      <td><b>oxygen</b></td>
      <td><b>latest</b></td>
      <td>latest</td>
      <td>9.5.0</td>
      <td>oxygen-3a</td>
      <td>9.5</td>
    </tr>
    <tr>
      <td><b>oxygen</b></td>
      <td>oxygen-9.5.0</td>
      <td>oxygen-9.5.0</td>
      <td>9.5.0</td>
      <td>Oxygen-3a</td>
      <td>9.5</td>
    </tr>
    <tr><th colspan=6>&nbsp;&nbsp;</th></tr>
    <tr>
      <td><b>master</b></td>
      <td><b>1.1.10</b></td>
      <td>1.1.10</td>
      <td>1.1.10</td>
      <td>oxygen-3a</td>
      <td>9.4</td>
    </tr>
    <tr><th colspan=6>&nbsp;</th></tr>
  </tbody>
</table>  

____  

**NOTE:**
<ul>
The **Master** branch is at _end-of-life_.  The **ewsdocker/debian-eclipse-php:1.1.10** (_Oxygen-3a_) release will no longer receive new features, and will be supported as a maintenance release.  Updates will only be released for fixes to existing structure and features  These will be released as "dash" releases (**-1**, **-2**, ...) to the **ewsdocker/debian-eclipse-php:1.1.10** final release.    

The reason for doing this is to split the development into multiple branches, initially to allow support for both the **Oxygen** and **Photon** Eclipse releases. The goal is to make it easier to support future branching.
</ul>
____  

[Command Line Interface&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-eclipse-php/wiki/CommandLineInterface)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Home](https://github.com/ewsdocker/debian-eclipse-php/wiki)  

