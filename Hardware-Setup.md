The initial development hardware setup is:

1. Target board, an OEM board based on Intel CE5300 chip.

2. A router, wired or wirelessly connected to internet through it's WAN port or Wifi. With at least two ethernet ports.

3. Host PC. Mine is running Ubuntu 15.04.

4. A USB-serial cable.

---

Both target board and Ubuntu PC connected to router through eth. The wifi on Host PC should be switched off.

USB-serial cable directs uart0 of the target board to Ubuntu PC.

---

tftp server should be set up on Ubuntu PC, as well as nfs server.