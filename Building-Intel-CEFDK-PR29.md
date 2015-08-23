# ISO images and Flavors

There are six iso images: base, gpl, cefdk, gateway, media, and xwindow.

They are essentially two flavors of (embedded) linux distro. 

Gateway flavor: base, gpl, cefdk, gateway. (I didn't go this way)

Multimedia / Set-Top-Box flavor: base, gpl, cefdk, media, and xwindow.

# Installation order

The installation should follow this order:

1. base
2. gpl
3. cefdk
4. media or xwindow, the order doesn't matter.

# Layout Directories

```
[PROJECT DIR]
    iso         # directory, for mounting ISO
    PR_29       # directory, put all six ISO images here
    workspace   # directory, we will work here  
```



