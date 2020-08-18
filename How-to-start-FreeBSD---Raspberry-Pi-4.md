# requirement
- working PC
  - FreeBSD / amd46
- install u-boot-rpi4
  - `pkg install -y u-boot-rpi4`

# fetch FreeBSD current image for Raspberry Pi 3

download a current image for Raspberry Pi 3 from https://download.freebsd.org/ftp/snapshots/ISO-IMAGES/13.0/

```
fetch https://download.freebsd.org/ftp/snapshots/ISO-IMAGES/13.0/FreeBSD-13.0-CURRENT-arm64-aarch64-RPI3-20200813-r364182.img.xz
```

# write a image to SD card

```
xzcat FreeBSD-13.0-CURRENT-arm64-aarch64-RPI3-20200806-r363935.img.xz | dd of=/dev/da0 bs=8k
```

# mount FAT partition at SD card

```
mount_msdosfs /dev/da0s1 /mnt
```

# change u-boot.bin

## 1/2/4 GB memory model
```
mv /mnt/u-boot.bin  /mnt/u-boot.bin.rpi3
cp /usr/local/share/u-boot/u-boot-rpi4/u-boot.bin /mnt/.
```

## 8 GB memory model


# unmount FAT partition

```
umount /mnt
```
