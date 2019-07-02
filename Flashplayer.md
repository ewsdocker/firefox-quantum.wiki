### Flashplayer Support  
Flashplayer support is available starting with the _9.5.1_ release.  

   * **Table of Contents**
      * [Background](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#background)  
      * [Installing Adobe Flashplayer Plugin](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#installing-adobe-flashplayer-plugin)  
      * [Updating Flashplayer](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#updating-flashplayer)  
      * [Known issues](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#known-issues)  
      * [Adobe Software Licensing Agreement](https://github.com/ewsdocker/debian-firefox/wiki/Flashplayer#adobe-software-licensing-agreement)  

#### Background  
The Adobe Flashplayer is no longer shipped with Debian 9.  The [FlashPlayer](https://wiki.debian.org/FlashPlayer) page on [Debian Wiki](https://wiki.debian.org) states:
<ul>
  "...Flash will be EOL at the end of 2020 so you should migrate any use of Flash to HTML5 as soon as possible."  
  
</ul>  
Of course, that message is to the web site developer, not the browser user.  Until the developer stops using Flash, browsers should support it.

The _9.5.1_ release, based upon Firefox 62.0.3, provides optional support for the latest Adobe Flashplayer release,  
_9.5.2_ is based upon Firefox 64.0,  
_9.5.3_ adds support for Firefox 64.0, and

#### Installing Adobe Flashplayer Plugin  
The following post-installation procedure for Firefox installs the latest Adobe Flashplayer plugin.  This procedure can only be performed after the initial Firefox startup, or Firefox will delete the plugin.

<ol>
  <li>
    Start the Firefox container and let the browser complete the startup.
  </li>
  
  <li>
    Execute a console terminal and enter the following command:
    
    docker exec -it debian-firefox-9.6.0 /bin/bash

   to bring up a _bash_ console prompt inside the Firefox container.
    
  </li>
  
 <li>
    Enter the following command to install the Flashplayer plugin:
    
    lmsInstallFlash  

 </li>  
  
  <li>  
   After the installation completes, exit the Firefox console, then exit the Firefox container.  
 </li>  
  
  <li>
    Start the Firefox container and enter the following command in the browser's menu bar  
    
    about:addons  
  </li>

  <li>
   On the Add-ons page, locate <b>Shockwave Flash</b> and change the setting on the right from 
    
    Ask to Activate 
    
   to
    
     Activate Always
  </li>
  
  <li>  
  
   Navigate to the [Flash Video Example Test page](http://www.dhs.state.il.us/accessibility/tests/flash/video.html).
 <ol type="A" start="1">
  <li>
   Right click on the flash player video surface;
  </li>
  <li>
   Select the <b>settings</b> item on the drop-down menu;
  </li>
  <li>
   Select the <b>display</b> (leftmost) icon at the bottom of the pop-up;
  </li>
  <li>
   Uncheck the <b>Enable hardware accelleration</b> check box;
  </li>
  <li>
   Close the pop-up box.
  </li>

 </ol>
 </li>

  <li>
    Enter the following command in the browser's menu bar

    about:preferences

  </li>

  <li>
   Scroll down to the section labelled <b>Performance</b> and un-check the following 2 boxes:  

    User recommended performance settings
    Use hardware acceleration when available

  </li>
</ol>

#### Updating Flashplayer  
Re-running the steps in [Installing Adobe Flashplayer Plugin](EdgeTesting#installing-adobe-flashplayer-plugin), above, will upgrade the plugin to the latest release, if there is one.

#### Known issues  
Remember this is still "bleeding-edge", so some problems have not been resolved yet, and those that have been resolved in today's EDGE (or _9.5.4_) version might be back in tomorrow's version.  

<ul>  
 <li>
  The Flashplayer is not stable and the video has a tendency to jitter and get choppy from time-to-time after being installed. 
  <ul><li>Seems to smooth out over time.</li></ul>
  </li>  
  <li>
   Problems with audio have been solved (maybe!).  
  </li>
</ul>  

#### Adobe Software Licensing Agreement
The [Personal Computer Software Licensing Agreement](https://wwwimages2.adobe.com/www.adobe.com/content/dam/acom/en/legal/licenses-terms/pdf/PlatformClients_PC_WWEULA-en_US-20150407_1357.pdf) is available as part of the [Adobe Software Licensing Agreement](https://wwwimages2.adobe.com/www.adobe.com/content/dam/acom/en/legal/licenses-terms/pdf/PlatformClients_PC_WWEULA-en_US-20150407_1357.pdf), from:

    https://wwwimages2.adobe.com/www.adobe.com/content/dam/acom/en/legal/licenses-terms/pdf/PlatformClients_PC_WWEULA-en_US-20150407_1357.pdf

