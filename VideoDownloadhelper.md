## Add-on Helper Applications  
Installing Firefox add-on external helper programs.  

   * **Table of Contents**
      * [Overview](https://github.com/ewsdocker/debian-firefox/wiki/VideoDownloadhelper#overview)  
      * [Video DownloadHelper - An example](https://github.com/ewsdocker/debian-firefox/wiki/VideoDownloadhelper#video-downloadhelper---an-example)  

____  
### Overview  
Firefox add-ons frequently require external helper programs to perform the desired task.  [Video DownloadHelper](https://www.downloadhelper.net) is one such add-on.  If it detects a file download request that it cannot perform within the browser environment, it will request that the user install a helper application.  
  

#### Video DownloadHelper - An example  
The Video DownloadHelper add-on is installed through the standard add-ons function (about:addons).  It comes equipped with it's own codecs and can use the browser for those downloads that it can decode.  For other files, an external helper application must be installed to download the file.  

The following steps will help to install the latest version of the Video DownloadHelper helper application:

<ol>
 <li>Install the Video DownloadHelper add-on from the Firefox configuration menu, or by entering the following command in the URL bar:  
 
    about:addons  

 </li>  

 <li>
  Browse to the following url  

    https://www.downloadhelper.net/install-coapp?browser=firefox

 </li>

 <li>
 Right-click on the Download button in the <b>Linux - 64 bits - targz</b> box, and select <b>Copy Link Location</b> to copy the command to download the tarball version.  
  <br /><br />
 </li>  

 <li>
  From the docker host console, enter the docker exec command to connect to the running debian-firefox-latest container with the interactive console bash environmentj (-it) option:
 
    docker exec -it debian-firefox-latest /bin/bash  

 </li>  

 <li>
  At the console prompt within the debian-firefox container (#), paste the download command from step 3, above, into the docker container console. It should be something like:  

    wget https://github.com/mi-g/vdhcoapp/releases/download/v1.2.4/net.downloadhelper.coapp-1.2.4-1_amd64.tar.gz  
   
 </li>
 <li>  
  When the download completes, execute the following commands on the container console:  

    tar xf net.downloadhelper.coapp-1.2.4-1_amd64.tar.gz -C /usr/local  
    /usr/local/net.downloadhelper.coapp-1.2.4/bin/net.downloadhelper.coapp-linux-64 install --system  

 </li>  

 <li>
  The container console may be closed as follows:

    exit

 </li>  
 
 <li>
  Check that any changes to the Video DownloadHelper add-on settings have persisted.  The installation of the helper application may have reset the settings.
 </li>  

</ol>  

____  

