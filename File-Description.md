# `artifacts`

This folder stores 'artifacts', that is, various kinds of files that is used in build process or to be copied to `output` folder. But they themselves are not modified during any process.

```
busybox-i686.md5               # md5 checksum for busybox-i686
cmdline.usb                    # cmdline for (bootable) usb driver
diagram.dot                    # graphviz diagram
diagram.ps                     # postscript file generated from dot file
example-preseed.txt            # example preseed file from debian documentation
gzip                           # statically-linked gzip, busybox in netboot initrd has no gzip
kbl_kernel_config              # kernel config file for kbl
ker-app                        # kernel version for linux-image and -headers deb naming
kernel_config                  # kernel config file for custom kernel
ker-rev                        # kernel revision for linux-image and -headers deb naming
kexec-tools-2.0.10.tar.gz.md5  # md5 checksum for kexec source tarball
netboot.tar.gz.md5             # md5 checksum for debian netboot tarball
post_inst                      # post-installation script for on-target installation
post_inst_hook                 # hook script for post-installation script
preseed.cfg                    # preseeding file for hacked netboot
spl-0.6.4.2.tar.gz.md5         # md5 checksum for spl source tarball
zfs-0.6.4.2.tar.gz.md5         # md5 checksum for zfs source tarball
```

## `preseeding.cfg`

This is the configuration file for debian installer preseeding. Preseeding is the technique to automate debian installation. We use this file to automate some (but not all) steps in usb-drive based installation.

## `post_inst`

This file is a script file put into the modifiled netboot initrd. At the last stage, select `exit to shell` in debian installation menu (by double click the `ESC` key), run this script manually.

## `post_inst_hook`

This script is put in `output/boot` folder and will be called by `post_inst` script. It is used to further customize the installation process, adding deb packages, adding python packages, deploying web service scripting files, etc.

## `ker-app` and `ker-rev`

There are two customizable string in `make-kpkg` command options.

* --append-to-version
* --revision

 

These two files contain strings affect the naming of linux-image and linux-headers package. They also affect the folder names for kernel modules and header files.

The concatenating rule for debian package is:

`linux-image-2.6.39.[ker-app]_[ker-rev]_i386.deb`

linux-headers-2.6.39. [ker-app] _ [ker-rev]_i386.deb

for example, if ker-app is `001` and ker-rev is `000` then:

linux-image-2.6.39. `001` _ `000` _i386.deb

linux-headers-2.6.39. `001` _ `000` _i386.deb  