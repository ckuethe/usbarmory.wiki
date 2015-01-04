QEMU does not support the MX53QSB, but it does support Cortex-A9 on a Versatile Express board. This is not a perfect replica of the USB Armory, but it should be sufficient for testing, such as [[Secure Boot]]
 
    $ make vexpress_ca9x4_config
    $ vi include/configs/vexpress_common.h  # add CONFIG_RSA, CONFIG_FIT_SIGNATURE, CONFIG_CMD_EXT2 
    $ make oldconfig  # or menuconfig
    $ env CROSS_COMPILE=arm-linux-gnueabihf- make -j4
    $ D=/tmp/linux-trustzone/boot
    $ mkdir -p $D
    $ cp u-boot* $D
    $ mv $D/u-boot $D/u-boot.elf

Once the [[QEMU MicroSD]] has been prepared, it can be booted with the command below. There is still some work to be done to get the emulator to boot from SD like a real usbarmory, and for uboot to interact with sdcard for environment storage.

    $ qemu-system-arm-trustzone -M vexpress-a9 -m 1024M -no-reboot -net user -net nic,model=lan9118 -nographic -drive format=raw,media=disk,if=sd,file=usbarmory_rootfs.img,index=0 -kernel linux-trustzone/boot/u-boot

The following [[uBoot]] commands are required for the previous qemu command to work

    setenv loadaddr 0x60008000
    setenv fdt_addr 0x67f00000
    setenv bootargs "root=/dev/mmcblk0p2 rw verbose console=ttyAMA0 mem=1024M panic=5 vmalloc=256M"
    fatload mmc 0:1 ${fdt_addr} vexpress-v2p-ca9.dtb
    fatload mmc 0:1 ${loadaddr} zimage
    bootz ${loadaddr} - ${fdt_addr}
