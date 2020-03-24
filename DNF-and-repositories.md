## List Repositories

`sudo dnf repolist`

List all repositories including disabled repositories

`sudo dnf repolist --enablerepo=*`

## Enable Repositories

`sudo dnf install chromium-browser-privacy --enablerepo=rpmfusion-free,rpmfusion-free-updates,rpmfusion-nonfree,rpmfusion-nonfree-updates`

Results

```
================================================================================
 Package           Arch   Version                       Repository         Size
================================================================================
Installing:
 chromium-browser-privacy
                   x86_64 80.0.3987.122-1.fc31          rpmfusion-free-updates
                                                                           83 M
Installing dependencies:
 clang-libs        x86_64 9.0.1-2.fc31                  updates            32 M
 codec2            x86_64 0.8.1-4.fc31                  fedora            280 k
 cuda-npp          x86_64 1:10.2.89-2.fc31              fedora-multimedia  58 M
 davs2-libs        x86_64 1.6-3.20190409gite4bcf6b.fc31 fedora-multimedia 311 k
 ffmpeg-libs       x86_64 1:4.2.2-4.fc31                fedora-multimedia 7.3 M
 hwloc-libs        x86_64 2.0.4-1.fc31                  fedora            2.0 M
 ilbc              x86_64 1.1.1-17.fc31                 fedora             66 k
 kvazaar-libs      x86_64 1.3.0-1.fc31                  fedora-multimedia 231 k
 lensfun           x86_64 0.3.2-22.fc31                 fedora            218 k
 libclc            x86_64 0.2.0-16.git9f6204e.fc31      fedora            9.5 M
 libdav1d          x86_64 0.5.2-1.fc31                  updates           361 k
 ocl-icd           x86_64 2.2.12-6.fc31                 fedora             51 k
 opencl-filesystem noarch 1.0-10.fc31                   fedora            7.3 k
 openpgm           x86_64 5.2.122-17.fc31               fedora            189 k
 rubberband        x86_64 1.8.2-3.fc31                  fedora            222 k
 vamp-plugin-sdk   x86_64 2.9.0-1.fc31                  updates           174 k
 vapoursynth-libs  x86_64 48-7.fc31                     fedora-multimedia 442 k
 vid.stab          x86_64 1.1.0-12.20190213gitaeabc8d.fc31
                                                        fedora             50 k
 xavs2-libs        x86_64 1.3-3.20190422giteae1e8b.fc31 fedora-multimedia 614 k
 xvidcore          x86_64 1.3.7-3.fc31                  rpmfusion-free-updates
                                                                          270 k
 zeromq            x86_64 4.3.2-1.fc31                  fedora            313 k
 zimg              x86_64 2.9.2-1.fc31                  fedora-multimedia 269 k
Installing weak dependencies:
 compiler-rt       x86_64 9.0.1-1.fc31                  updates           1.9 M
 libomp            x86_64 9.0.1-1.fc31                  updates           350 k
 libva-utils       x86_64 2.5.0-1.fc31                  fedora            534 k
 mesa-libOpenCL    x86_64 19.2.8-1.fc31                 updates           338 k
 pocl              x86_64 1.4-0.1.rc2.fc31              fedora            8.6 M

Transaction Summary
================================================================================
Install  28 Packages

Total download size: 207 M
Installed size: 760 M
Is this ok [y/N]: 
```