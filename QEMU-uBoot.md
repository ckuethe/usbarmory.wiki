QEMU does not support the MX53QSB, but it does support Cortex-A9 on a Versatile Express board. This is not a perfect replica of the USB Armory, but it should be sufficient for testing, such as [[Secure Boot]]
 
    $ make vexpress_ca9x4_config
    $ vi include/configs/vexpress_common.h  # add CONFIG_RSA, CONFIG_FIT_SIGNATURE, CONFIG_CMD_EXT2 
    $ make oldconfig  # or menuconfig
    $ env CROSS_COMPILE=arm-linux-gnueabihf- make -j4
    $ D=/tmp/linux-trustzone/boot
    $ mkdir -p $D
    $ cp u-boot* $D
    $ mv $D/u-boot $D/u-boot.elf

Once the [[QEMU MicroSD]] has been prepared, it can be partially booted with the command below - partially, because uboot loads the kernel but it doesn't seem to boot successfully ([Known Issue](http://lists.nongnu.org/archive/html/qemu-devel/2014-10/msg02250.html)). There is still some work to be done to get the emulator to boot from SD like a real usbarmory.

    $ qemu-system-arm-trustzone -M vexpress-a9 -m 1024M -no-reboot -net user -net nic,model=lan9118 -nographic -drive format=raw,media=disk,if=sd,file=usbarmory_rootfs.img,index=0 -kernel linux-trustzone/boot/u-boot
