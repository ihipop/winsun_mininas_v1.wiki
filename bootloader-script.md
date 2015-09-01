# CEFDK bootloader and tftp boot

```
tftp get 192.168.199.150 0x1000000 bzImage
tftp get 192.168.199.150 0x8000000 ramdisk.ext2.initrd.gz
ramdisk 0x8000000 0x8000000
bootkernel -b 0x1000000 "console=tty0 console=ttyS0,115200 root=/dev/ram0 rw init=/linuxrc ramdisk_size=64000000"
``` 