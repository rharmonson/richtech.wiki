[DRAFT]CentOS 7 Custom Media

```
sudo yum install syslinux xorriso
```

```
sudo mkdir /mnt/iso
sudo mount -t iso9660 -o loop ~/instmedia/CentOS-7-x86_64-DVD-1908.iso /mnt/iso
```

results

```
mount: /dev/loop14 is write-protected, mounting read-only
```

```
cd ~/
mkdir isobuild
sudo cp -r /mnt/iso/. ~/isobuild
```

```
sudo umount /mnt/iso
```

```
sudo mv ks.cfg isobuild/isolinux/
```

```
sudo sed -i '/append\ initrd/s/$/ inst.ks=cdrom:\/isolinux\/ks.cfg/' isobuild/isolinux/isolinux.cfg
```

```
sudo sed -i '/linuxefi/s/$/ inst.ks=cdrom:\/isolinux\/ks.cfg/' isobuild/EFI/BOOT/grub.cfg
```

```
sudo mount -o loop isobuild/images/efiboot.img /mnt/iso/
```

```
sudo sed -i '/linuxefi/s/$/ inst.ks=cdrom:\/isolinux\/ks.cfg/' /mnt/iso/EFI/BOOT/grub.cfg
sudo umount /mnt/iso
```

```
sudo xorriso -as mkisofs -o test.iso -V "CentOS 7 x86_64" -c isolinux/boot.cat -b isolinux/isolinux.bin -no-emul-boot -boot-load-size 4 -boot-info-table -eltorito-alt-boot -e images/efiboot.img -no-emul-boot -R -J isobuild/
```

```
sudo isohybrid test.iso
```

```
sudo implantisomd5 test.iso
```

```
sudo dd if=test.iso of=/dev/sdc bs=1M status=progress
```

Reference: https://forums.centos.org/viewtopic.php?t=71030