QEMU does not support the i.MX53 cpu, but it does support Cortex-A9 on a Versatile Express board. This is not a perfect replica of the USB Armory, but it should be sufficient for testing 
 
    $ make vexpress_ca9x4_config
    $ vi include/configs/vexpress_common.h  # add "#define CONFIG_RSA"
    $ make menuconfig # enable ext2/ext4, RSA/FIT support
    $ env CROSS_COMPILE=arm-linux-gnueabihf- make -j4
    $ D=/tmp/linux-trustzone/boot
    $ mkdir -p $D
    $ cp u-boot $D/u-boot.elf
    $ cp u-boot.bin u-boot.imx $D