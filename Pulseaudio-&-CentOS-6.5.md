#Pulseaudio & CentOS 6.5

##Configuration
System configuration file exists `/etc/pulse/daemon.conf`.

User configuration file can be created `~/.pulse/daemon.conf`. System configuration will be the defaults unless superseded by users'.

Common settings:
```
resample-method = src-sinc-best-quality
default-sample-format=s24le
default-sample-rate=44100
```

Reset pulseaudio for changes to take effect using
```
pulseaudio -k
```