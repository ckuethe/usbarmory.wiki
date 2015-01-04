QEMU does not support the MX53QSB, but it does support Cortex-A9 on a Versatile Express board. This is not a perfect replica of the USB Armory, but it should be sufficient for testing many userland applications as well as [[Secure Boot]].

The configuration below assumes a Versatile Express board; no attempt has been made to test a more generic build.

    $ wget https://www.kernel.org/pub/linux/kernel/v3.x/testing/linux-3.19-rc2.tar.xz
    $ tar xf linux-3.19-rc2.tar.xz
    $ export ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf-
    $ make vexpress_defconfig
    # add "console=ttyAMA0,115200 panic=5" to kernel args, Block Layer > Large Files
    $ make menuconfig
    $ make -j4 zImage uImage LOADADDR=0x04080000 dtbs modules
    $ mkdir -p /tmp/linux-trustzone/boot
    $ cp arch/arm/boot/{,z,u}Image arch/arm/boot/dts/vexpress*ca9*dtb /tmp/linux-trustzone/boot/
    $ make modules_install INSTALL_MOD_PATH=/tmp/linux-trustzone
