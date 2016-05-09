# Fedora 23 & Virt Manager Installation

##Group Information

```
# dnf group info "Virtualization"

Group: Virtualization
 Description: These packages provide a virtualization environment.
 Mandatory Packages:
   virt-install
 Default Packages:
   libvirt-daemon-config-network
   libvirt-daemon-kvm
   qemu-kvm
   virt-manager
   virt-viewer
 Optional Packages:
   guestfs-browser
   libguestfs-tools
   python-libguestfs
   virt-top
```

##Group Installation

```
# dnf group install with-optional "Virtualization"
```

Results with

```
================================================================================
 Group           Packages                                                     
================================================================================
Marking packages as installed by the group:
 @Virtualization virt-install                  virt-viewer        virt-top    
                 libguestfs-tools              qemu-kvm           virt-manager
                 python-libguestfs             libvirt-daemon-kvm guestfs-browser
                 libvirt-daemon-config-network                                
================================================================================
 Package                  Arch        Version                Repository    Size
================================================================================
Installing:
 ORBit2                   x86_64      2.14.19-14.fc23        fedora       180 k
 binutils                 x86_64      2.25-17.fc23           updates      5.6 M
 cpp                      x86_64      5.3.1-6.fc23           updates      8.3 M
 gamin                    x86_64      0.1.10-22.fc23         updates      124 k
 gcc                      x86_64      5.3.1-6.fc23           updates       19 M
 glibc-devel              x86_64      2.22-11.fc23           updates      910 k
 glibc-headers            x86_64      2.22-11.fc23           updates      494 k
 gnome-vfs2               x86_64      2.24.4-19.fc23         fedora       384 k
 gnome-vfs2-common        noarch      2.24.4-19.fc23         fedora       396 k
 guestfs-browser          x86_64      0.2.3-3.fc23           updates      1.3 M
 hexedit                  x86_64      1.2.13-7.fc23          fedora        44 k
 hivex                    x86_64      1.3.11-11.fc23         fedora        98 k
 isl                      x86_64      0.14-4.fc23            fedora       490 k
 kernel-headers           x86_64      4.4.8-300.fc23         updates      1.0 M
 libIDL                   x86_64      0.8.14-10.fc23         fedora        90 k
 libbonobo                x86_64      2.32.1-8.fc22          fedora       442 k
 libgnome                 x86_64      2.32.1-10.fc23         fedora       745 k
 libguestfs               x86_64      1:1.32.4-1.fc23        updates      1.9 M
 libguestfs-tools         noarch      1:1.32.4-1.fc23        updates       42 k
 libguestfs-tools-c       x86_64      1:1.32.4-1.fc23        updates      3.4 M
 libldm                   x86_64      0.2.3-8.fc23           fedora        55 k
 libmpc                   x86_64      1.0.2-4.fc23           fedora        55 k
 libvirt-python           x86_64      1.2.18-1.fc23          fedora       247 k
 lsscsi                   x86_64      0.28-2.fc23            fedora        56 k
 ocaml                    x86_64      4.02.2-4.fc23          fedora       6.2 M
 ocaml-camomile           x86_64      0.8.5-10.fc23          fedora       593 k
 ocaml-camomile-data      x86_64      0.8.5-10.fc23          fedora       2.1 M
 ocaml-compiler-libs      x86_64      4.02.2-4.fc23          fedora       1.9 M
 ocaml-runtime            x86_64      4.02.2-4.fc23          fedora       2.0 M
 perl-Sys-Guestfs         x86_64      1:1.32.4-1.fc23        updates      324 k
 perl-Sys-Virt            x86_64      1.2.16-3.fc23          fedora       256 k
 perl-hivex               x86_64      1.3.11-11.fc23         fedora        54 k
 perl-libintl             x86_64      1.20-18.fc23           fedora       801 k
 pycairo                  x86_64      1.10.0-2.fc23          fedora       515 k
 python-chardet           noarch      2.2.1-3.fc23           fedora       231 k
 python-gobject           x86_64      3.18.2-1.fc23          updates       21 k
 python-ipaddr            noarch      2.1.10-3.fc23          fedora        40 k
 python-libguestfs        x86_64      1:1.32.4-1.fc23        updates      194 k
 python-libxml2           x86_64      2.9.3-2.fc23           updates      229 k
 python-requests          noarch      2.10.0-1.fc23          updates      107 k
 python-six               noarch      1.9.0-3.fc23           fedora        34 k
 python-urllib3           noarch      1.15.1-1.fc23          updates      128 k
 python-xpyb              x86_64      1.3.1-5.fc23           fedora       138 k
 python2-pysocks          noarch      1.5.6-2.fc23           updates       25 k
 scrub                    x86_64      2.5.2-7.fc23           fedora        45 k
 supermin                 x86_64      5.1.16-2.fc23          updates      330 k
 virt-install             noarch      1.3.2-2.fc23           updates       92 k
 virt-manager             noarch      1.3.2-2.fc23           updates      631 k
 virt-manager-common      noarch      1.3.2-2.fc23           updates      1.1 M
 virt-top                 x86_64      1.0.8-16.fc23          fedora       489 k
 virt-viewer              x86_64      3.0-1.fc23             updates      366 k
 zerofree                 x86_64      1.0.3-4.fc23           fedora        28 k

Transaction Summary
================================================================================
Install  52 Packages

Total download size: 64 M
Installed size: 241 M
Is this ok [y/N]: 
```