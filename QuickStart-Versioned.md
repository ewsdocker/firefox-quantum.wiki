## Quick Start - debian-firefox:9.6.0  
The information on this page has been designed to get the debian-firefox:9.6.0 container built as quickly as possible.  
  
   * **Table of Contents**
      * [Installing debian-firefox ](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#installing-debian-firefox)
         * [Usage](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#usage)
         * [Environment Variables](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#environment-variables)
         * [Data Volumes](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#data-volumes)
      * [Running debian-firefox 9.6.0](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#running-debian-firefox)
         * [Mapping run-time resources](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#mapping-run-time-resources)  
            * [Mapping Data Volumes](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#mapping-data-volumes)  
         * [Persistence](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#persistence)
         * [Timestamps](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#timestamps)  
         * [X11 Server](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#x11-server)  
         * [UIDs and GIDs](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned##uids-and-gids)  
            * [About user namespaces](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#about-user-namespaces) 
            * [Running outside user namespaces](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#running-outside-user-namespaces)
            * [Specifying UID and GID](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#specifying-uid-and-gid)  

____  
### Installing debian-firefox  

**NOTE**: The Docker command provided in this quick start is given as an example
and parameters should be adjusted to your need.

Install the debian-firefox:9.6.0 docker container and configure the docker host with the following command:  

    docker run --rm \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-firefox-9.6.0:/root \
               --name=debian-firefox-9.6.0-setup \
          ewsdocker/debian-firefox:9.6.0 lms-setup  
  
The install script (above) should **only** be run once after installing a **new** debian-firefox docker container.  
## Usage

### Environment Variables
The following table shows the setting of container value(s):  

<ul>
<table>
 <thead>
  <tr>
   <th>Container Variable</th>
   <th>Suggested value</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td valign="top">&nbsp;<b>LMS_BASE</b>&nbsp;</td>
   <td>&nbsp;set to same value as /usrlocal<br>
       &nbsp;(used only for <b>lms-setup</b>)&nbsp;&nbsp;</td>
  </tr>
  <tr>
   <td valign="top">&nbsp;<b>LMSBUILD_VERSION</b>&nbsp;</td>
   <td>&nbsp;(<b>OPTIONAL</b>)<br>
       &nbsp;&nbsp;set to custom version (e.g. - latest)<br>
       &nbsp;&nbsp;(used only for <b>lms-setup</b>)&nbsp;&nbsp;</td>
  </tr>
 </tbody>
</table>
</ul>  

### Data Volumes  
Assuming the values shown above, the following table shows the mapping of the _docker host directories_ to the corresponding _container volumes_:

<ul>
<table>
 <thead>
  <tr>
   <th>Container Volume</th>
   <th>Description</th>
   <th>Host Directory</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td valign=top>/userbin</td>
   <td>Storage for user-defined scripts.</td>
   <td valign=top>~/bin</td>
  </tr>
  <tr>
   <td valign=top>/usrlocal</td>
   <td>Defines the path to the user's <i>local</i> folder. This defines where the
       the standard folder <i>/usr/local</i> in the container is located on the
       docker host.</td>
   <td valign=top>~/.local</td>
  </tr>
  <tr>
   <td valign=top>/conf</td>
   <td>Location of the ewsdocker persistent configuration files on the docker host.
   <td valign=top>~/.config/docker</td>
  </tr>
  <tr>
   <td valign=top>/root</td>
   <td>Location of the debian-firefox persistent configuration files on the docker host.</td>
   <td valign=top>~/.config/docker/debian-firefox-latest
  </tr>
 </tbody>
</table>
</ul>  

____  
## Running debian-firefox  
After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:  

 - the user-defined executable scripts have been copied to ~/bin;  
 - the application desktop file(s) have been copied to ~/.local/share/applications, and are availablie in any _task bar_ menu;  
 - the associated debian-firefox-**9.6.0** executable script (shown below) will be found in ~/.local/bin, and _should_ be customized with proper local volume names.   

Start the debian-firefox docker container with the following command:


    docker run -e DISPLAY=unix${DISPLAY} \
               --device /dev/snd \
               -v /dev/shm:/dev/shm \
               -v /etc/localtime:/etc/localtime:ro \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v ${HOME}/.config/docker/debian-firefox-9.6.0:/root \
               -v ${HOME}/.config/docker/debian-firefox-9.6.0/workspace:/workspace \
               -v ${HOME}/Downloads:/Downloads \
               --name=debian-firefox-9.6.0 \
           ewsdocker/debian-firefox:9.6.0  

## Mapping run-time resources  

### Mapping Data Volumes  
Assuming the values shown above, the following table shows the mapping of the _docker host directories_ to the corresponding _container volumes_:

<ul>
<table>
 <tbody>
  <tr>
    <td valign=top><b>&nbsp;/workspace&nbsp;</b></td>
    <td>
      &nbsp;Maps the <b>/workspace</b> directory on the docker <i>container</i> to the user-defined <b>workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      &nbsp;For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/workspace:/workspace</b>
      <br><br>
      &nbsp;will map the <b>/workspace</b> directory on the docker <i>container</i> to the user's <b>~/workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr><td colspan=2>&nbsp;</td></tr>
  <tr>
    <td valign=top >&nbsp;<b>/userbin</b>&nbsp;</td>
    <td>
      &nbsp;Maps the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      &nbsp;For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>-v ${HOME}/bin:/userbin</b>
      <br><br>
      &nbsp;will map the <b>/userbin</b> directory on the docker <i>container</i> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
 </tbody>
</table>  
</ul>  

### Persistence  

In order to persist the Firefox application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    -v ${HOME}/.config/docker/debian-firefox-9.6.0:/root  

Since the information is stored in the docker _container_ /root directory, this statement maps the user's ~/.config/docker/debian-firefox-9.6.0 docker _host_ directory to the /root directory in the docker _container_.  

### Timestamps  

It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    -v /etc/localtime:/etc/localtime:ro  


### X11 Server  

The debian-firefox image is based on the [debian-openjre](https://github.com/ewsdocker/debian-openjre/wiki) and the [debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki) docker images. These docker images provide the X11-Server stack and several GUI system elements.  The X11-Server stack is configured in the _docker run_ command as follows:

    docker run --device /dev/snd \
               -e DISPLAY=unix${DISPLAY} \
               -v /tmp/.X11-unix:/tmp/.X11-unix \
               -v ${HOME}/.Xauthority:${HOME}/.Xauthority \
               -v /dev/shm:/dev/shm \
               

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.

### UIDs and GIDs
**debian-firefox** is designed to be used on a Linux system configured to support _Docker user namespaces_.  

#### About user namespaces  
The _user namespace_ is the mechanism for remapping user-ids (UIDs) inside a container to a restricted user outside of the container.  The process is owned by root inside the container, but it's owned by the subordinate UID outside of the container. 

Docker implements user namespaces through the userns-remap mechanism, forcing the remapped Docker Engine to operate in its' own environment, with its' own container directory.

Refer to the [ewsdocker UserNS-Overview](https://github.com/ewsdocker/ewsdocker.github.io/wiki/UserNS-Overview) wiki page for a more in-depth discussion of Docker user-namespaces and resources.  

### Running outside user namespaces
To disable _user namespace_ remapping on a container, include the following flag in the docker run or docker start command:

    --userns=host

With user namespace disabled the container, which is running as root (0), will also
be root outside the container.  Therefore, a restricted UID and GID must be specified.

### Specifying UID and GID  
Specifying the user that the application should run as is performed by passing the preferred user ID and group ID to the container using the LMSUSER\_UID and LMSUSER\_GID environment variables:

    -e LMSUSER_UID=1000 \
    -e LMSUSER_GID=1000 \

