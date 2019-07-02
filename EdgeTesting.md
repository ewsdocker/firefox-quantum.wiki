## Bleeding-edge Testing  

   * **Table of Contents**  
      * [Download and Re-tag](https://github.com/ewsdocker/debian-firefox/wiki/EdgeTesting#download-and-re-tag)
      * [Running debian-firefox:9.6.1](https://github.com/ewsdocker/debian-firefox/wiki/EdgeTesting#running-debian-firefox)

The _bleeding-edge_ development tag **edge** is the next **Docker** tag release(s).  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **9.6.1** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

**debian-firefox:edge**  

#### Download and Re-tag  
<ul>

**edge** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.6.1**.

    docker pull ewsdocker/debian-firefox:edge
    docker tag ewsdocker/debian-firefox:edge ewsdocker/debian-firefox:9.6.1
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-firefox-9.6.1:/root \
               --name=debian-firefox-9.6.1 \
           ewsdocker/debian-firefox:9.6.1 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-firefox:edge  

#### Running debian-firefox  
To create and run the container, select **Firefox (9.6.1)** from the _Graphics_ category of any desktop menu, or the following should work from the command-line:

    ~/.local/bin/debian-firefox-9.6.1 &&

</ul>  

