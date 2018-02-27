# This is taken from issue [#21](https://github.com/PowerNex/PowerNex/issues/21)
```
Research:
    http://forum.osdev.org/viewtopic.php?f=1&t=29903
    http://vmware-svga.sourceforge.net/index.old.html
    http://f.osdev.org/viewtopic.php?t=28766&p=242933
    https://sourceforge.net/p/vmware-svga/git/ci/master/tree/doc/svga_interface.txt
    https://01.org/sites/default/files/documentation/intel-gfx-prm-osrc-bdw-vol11-display_3.pdf

Will probably target VMWare SVGA-II.
But this is after #31

QEMU seems to support the first version of BGA (0xB0C0).
Use this for higher resolution?
http://wiki.osdev.org/BGA
http://bochs.sourceforge.net/cgi-bin/lxr/source/iodev/display/vga.h

Looks like QEMU supports all BGA versions, more research is needed.
https://github.com/qemu/qemu/blob/331ac65963ab74dd84659b748affa0b111486f06/hw/display/vga.c
https://github.com/qemu/qemu/blob/331ac65963ab74dd84659b748affa0b111486f06/hw/display/vga_int.h#L50

https://github.com/pdoane/osdev/
```