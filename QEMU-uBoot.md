QEMU does not support the MX53QSB, but it does support Cortex-A9 on a Versatile Express board. This is not a perfect replica of the USB Armory, but it should be sufficient for testing, such as [[Secure Boot]]
 
    $ make vexpress_ca9x4_config
    $ vi include/configs/vexpress_common.h  # add CONFIG_RSA, CONFIG_FIT_SIGNATURE, CONFIG_CMD_EXT2 
    $ make menuconfig # enable ext2/ext4, RSA/FIT support
    $ env CROSS_COMPILE=arm-linux-gnueabihf- make -j4
    $ D=/tmp/linux-trustzone/boot
    $ mkdir -p $D
    $ cp u-boot* $D
    $ mv $D/u-boot $D/u-boot.elf