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

## Enable multiple devpts
```
Device Drivers  --->
  Character devices  --->
    [*] Unix98 PTY support
    [*]   Support multiple instances of devpts
```

## Enable more EXT4 features
```
File systems  --->
  <*> The Extended 4 (ext4) filesystem
    [*]   Ext4 extended attributes
    [*]     Ext4 POSIX Access Control Lists
    [*]     Ext4 Security Labels 
```

## Enable NTFS support with write
```
File systems  --->
  DOS/FAT/NT Filesystems  --->
    <*> NTFS file system support
      [ ]   NTFS debugging support (NEW)
      [*]   NTFS write support 
```

## Enable debugfs 
```
Kernel hacking  ---> 
  [*] Debug Filesystem 
```