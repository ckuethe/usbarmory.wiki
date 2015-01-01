## Reading List
* [[http://boundarydevices.com/secure-boot-on-i-mx6-nitrogen6x-boards/]]
* [[http://cache.freescale.com/files/32bit/doc/app_note/AN4581.pdf]]
* [[http://bunniefoo.com/novena/IMX6DQ6SDLSRM_security.pdf]]
* [[http://www.denx-cs.de/doku/?q=m28verifiedboot]]
* [[http://lwn.net/Articles/571031/]]
* [[https://github.com/ckuethe/uboot-denx/tree/master/doc/uImage.FIT]]
* [[http://events.linuxfoundation.org/sites/events/files/slides/elce-2014.pdf]]
* [[http://www.denx.de/wiki/pub/U-Boot/MiniSummitELCE2013/U-Boot_verified_RSA_boot_flow_on_arm_target.pdf]]

## HowTo
1. uboot: make vexpress_ca9x4_config
1. uboot: add "#define CONFIG_RSA" to vexpress_common.h
1. uboot: make menuconfig  # enable FIT images with signature checking
1. uboot: env CROSS_COMPILE=arm-linux-gnueabihf- make -j4
1. uboot: do some stuff to make a signed FIT ...
1. qemu: how to emulate high assurance boot with code signing in qemu?
1. qemu: how to boot a disk image through uboot?
1. linux/uboot: build small verified initrd, embedded in the FIT?
1. linux: how to verify disk integrity?
1. linux: how to sign userland?
1. linux: how to execute only signed userland?