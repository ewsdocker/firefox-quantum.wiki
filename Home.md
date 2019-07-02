### ewsdocker/debian-firefox  
**Firefox 64.0 in a Docker image.**  
____
## Table of Contents

   * [debian-firefox](https://github.com/ewsdocker/debian-firefox/wiki/)  
      * [Newest Version](https://github.com/ewsdocker/debian-firefox/wiki/Home#newest-version)
      * [Overview](https://github.com/ewsdocker/debian-firefox/wiki/Home#overview)  
      * [Latest vs Versioned Release](https://github.com/ewsdocker/debian-firefox/wiki/Home#latest-vs-versioned-release)  
         * [Versioned releases](https://github.com/ewsdocker/debian-firefox/wiki/Home#versioned-releases)  
         * [Latest releases](https://github.com/ewsdocker/debian-firefox/wiki/Home#latest-releases) 
         * [Suggested use](https://github.com/ewsdocker/debian-firefox/wiki/Home#suggested-use)  


   * [Quick Start - latest release](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart)
      * [Installing debian-firefox](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#installing-debian-firefox)
         * [Usage](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#usage)
         * [Environment Variables](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#environment-variables)
         * [Data Volumes](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#data-volumes)
      * [Running debian-firefox](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#running-debian-firefox)
         * [Mapping run-time resources](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#mapping-run-time-resources)  
            * [Mapping Data Volumes](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#mapping-data-volumes)  
         * [Persistence](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#persistence)
         * [Timestamps](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#timestamps)  
         * [X11 Server](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#x11-server)  
         * [UIDs and GIDs](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart##uids-and-gids)  
            * [About user namespaces](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#about-user-namespaces) 
            * [Running outside user namespaces](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#running-outside-user-namespaces)
            * [Specifying UID and GID](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart#specifying-uid-and-gid)  


   * [Quick Start - 9.6.0](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned)
      * [Installing debian-firefox 9.6.0](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#installing-debian-firefox)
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


   * [Command-line Interface](https://github.com/ewsdocker/debian-firefox/wiki/CommandLineInterface)
      * [Persisting Container Modifications](https://github.com/ewsdocker/debian-firefox/wiki/CommandLineInterface#persisting-container-modifications)  


   * [Bleeding-edge Testing ](https://github.com/ewsdocker/debian-firefox/wiki/EdgeTesting#bleeding-edge-testing)  
      * [Download and Re-tag](https://github.com/ewsdocker/debian-firefox/wiki/EdgeTesting#download-and-re-tag)
      * [Running debian-firefox:9.6.1](https://github.com/ewsdocker/debian-firefox/wiki/EdgeTesting#running-debian-firefox)
   

   * [Flashplayer Support](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer)
      * [Background](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#background)  
      * [Installing Adobe Flashplayer Plugin](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#installing-adobe-flashplayer-plugin)  
      * [Updating Flashplayer](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#updating-flashplayer)  
      * [Known issues](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#known-issues)  
      * [Adobe Software Licensing Agreement](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#adobe-software-licensing-agreement)  


   * [Add-on Helper Applications](https://github.com/ewsdocker/debian-firefox/wiki/VideoDownloadhelper)
      * [Overview](https://github.com/ewsdocker/debian-firefox/wiki/VideoDownloadhelper#overview)  
      * [Video DownloadHelper - An example](https://github.com/ewsdocker/debian-firefox/wiki/VideoDownloadhelper#video-downloadhelper---an-example)  


   * [Docker Tags](https://github.com/ewsdocker/debian-firefox/wiki/DockerTags)  
      * [Docker Tag History](https://github.com/ewsdocker/debian-firefox/wiki/DockerTags#docker-tag-history)
   

   * [License](https://github.com/ewsdocker/debian-firefox/wiki/License)

#### Newest Version  

<table>
  <thead>
    <tr>
      <th>&nbsp;Docker Tag&nbsp;</th>
      <th>&nbsp;Git Version&nbsp;</th>
      <th>&nbsp;Firefox Version&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th colspan=3><br>Newest Version<br><br></th>
    </tr>
    <tr>
      <th><b>latest</b></th>
      <th>9.6.0</th>
      <th>64.0</th>
    </tr>
    <tr>
      <th><b>9.6.0</b></th>
      <th>9.6.0</th>
      <th>64.0</th>
    </tr>
    <tr>
      <th colspan=3><br>Edge<br><br></th>
    </tr>
    <tr>
      <th><b>edge</b></th>
      <th>9.6.1</th>
      <th>64.0</th>
    </tr>
  </tbody>
</table>  

### Overview  

**ewsdocker/debian-firefox** is built upon [ewsdocker/debian-openjre](https://github.com/ewsdocker/debian-openjre/wiki), which is built upon [ewsdocker/debian-base-gui](https://github.com/ewsdocker/debian-base-gui/wiki), and provides the current Firefox in a Docker image.  

### Latest vs Versioned Release
What is the difference between the _Latest_ and the versioned (e.g. - _9.6.0_) release?
  
#### Versioned releases
_Versioned_ releases, such as _9.6.0_, are assigned a fixed value Docker tag to provide isolation between releases (refer to [Docker Tags](https://github.com/ewsdocker/debian-firefox/wiki/DockerTags)).  

The character of the isolation is determined by the settings in the setup and run scripts (refer to the [Usage](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#usage) and [Mapping run-time resources](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned#mapping-run-time-resources) sub-sections of [Quick Start 9.6.0](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned)).  Specifically, the provided scripts make the 2 following volume assignments to persist the configuration and workspace folders between different version containers and containers generated from the same version release:  

    -v ~{HOME}/.config/docker/debian-firefox-9.6.0:/root \  
    -v ~{HOME}/.config/docker/debian-firefox-9.6.0/workspace:/workspace \  

The general form of the persistent container volumes being:  

    -v <docker host configuration folder>-<version>:/root  
    -v <docker host configuration folder>-<version>/workspace:/workspace  

Naturally, these volumes can be re-assigned in any manner - this is just an explanation of the planned usage.

_Versioned_ releases should be installed and started following the steps in [4. Quick Start 9.6.0](https://github.com/ewsdocker/debian-firefox/wiki/QuickStart-Versioned).  

#### Latest releases
The _Latest_ release is the newest _Versioned_ release (e.g. - _9.6.0_) re-tagged as _Latest_.  

_Latest_ releases are assigned a fixed Docker tag of _latest_ to provide isolation from _Versioned_ releases.  All releases tagged _latest_ share the same configuration and workspace folders.  Specifically, the provided scripts make the 2 following volume assignments to persist the configuration and workspace folders between _latest_ version containers:  

    -v ~{HOME}/.config/docker/debian-firefox-latest:/root \  
    -v ~{HOME}/.config/docker/debian-firefox-latest/workspace:/workspace \  

The general form of the persistent container volumes being:  

    -v <docker host configuration folder>-latest:/root  
    -v <docker host configuration folder>-latest/workspace:/workspace  

#### Suggested use  
The _latest_ release is easiest to use. However, this gives absolutely no isolation between the currently installed _latest_ version and newly created _latest_ versions. Upgrading to a newer _latest_ version will also upgrade the _latest_ folder contents, and may make it impossible to go back after testing.  

A simple solution would be to utilize the _Versioned_ release to perform isolated testing of the new version of the container before committing to an update to the _Latest_ release.   

