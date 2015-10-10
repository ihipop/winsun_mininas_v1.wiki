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

