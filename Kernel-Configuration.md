# Standard Kernel

## Enable kexec
```
Processor type and features  --->
  [*] kexec system call
```

## Enable devtmpfs
```
Device Drivers  --->
  Generic Driver Options  --->
    [*] Maintain a devtmpfs filesystem to mount at /dev
    [ ]   Automount devtmpfs at /dev, after the kernel mounted the rootfs (NEW) 
```

## Enable more EXT4 features
```
File systems  --->
  <*> The Extended 4 (ext4) filesystem
    [*]   Ext4 extended attributes
    [*]     Ext4 POSIX Access Control Lists
    [*]     Ext4 Security Labels 
```
