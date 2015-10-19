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

* `--append-to-version`
* `--revision`

The first string will be concatenated to kernel version (`uname -r`), it will also infect the kernel module and linux header file folder name.

For example, if `--append-to-version=-001` is provided, the kernel version will be `2.6.39-001`. The corresponding kernel module folder will be `/lib/modules/2.6.39-001` and the header file folder will be `/usr/src/linux-headers-2.6.39-001`. Also, in `/boot` folder, you will find `vmlinuz-2.6.39-001`, `System.map-2.6.39-001`, `initrd.img-2.6.39-001`, `config-2.6.39-001`, etc.

**NOTICE:** The dash (`-`) in `-001` is a part of `append-to-version` string. Without it, the kernel version will look like `2.6.39001`. In the project, we use dot (`.`) as the prefix, so the kernel string looks like `2.6.39.001`.

It is possible to build different kernel image and headers deb package with different `append-to-version`, and install all of them simultaneously. This is exactly the way the Debian or Ubuntu install kernel and headers packages. The advantages of this scheme, is that, you can install newer kernel or revert to previous one, smoothly.

The `revision` string is just a string embedded in the deb package name. It will not affect kernel version string, any kernel-related file name or folder name. If you install another kernel deb package with the same version and `append-to-version` string, but with different revision string, the package management system will simply overwrite the older file, rather than create a new copy. This is probably not what you want and sometimes dangerous. So this string is mainly for developers to tag different kernel or header packages.

Both strings will be embedded into the deb package name. The rule is, for example:

`linux-images-2.6.39[append-to-version]_[revision]_i386.deb`



