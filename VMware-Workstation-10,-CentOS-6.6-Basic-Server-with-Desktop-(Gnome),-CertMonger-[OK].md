#VMware Workstation 10, CentOS 6.6, Basic Server with Desktop (Gnome), CertMonger [OK]

After the installation of CentOS 6.6 using the option of Basic Server with Desktop option, boot appears to halt after Certmonger. This is due to missing X Window System components which can be corrected at install by selecting X Windows System as a installed component.

After installation, execute the following as root then reboot.
```
# yum groupinstall "X Window System"
```

Done!

