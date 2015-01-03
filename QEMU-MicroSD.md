This looks a lot like [[Manual Build]]. Build [[QEMU uBoot]] and [[QEMU Kernel]] first...

    $ truncate --size 1G Q_sbarmory.img
    $ losetup --find --show Q_sbarmory.img # assuming this returns "/dev/loop0"
    $ echo '2,,0x83,*' | sfdisk --in-order --Linux --unit M /dev/loop0
    $ partprobe /dev/loop0
    $ mkfs.ext4 -L usbarmory /dev/loop0p1
    $ mount /dev/loop0p1 /mnt
    $ qemu-debootstrap --arch=armhf wheezy /mnt https://mirrors.kernel.org/debian/
    $ rsync -rv /tmp/linux-trustzone/ /mnt
    $ umount /mnt
    $ cp /tmp/linux-trustzone/boot/uboot.bin pflash.img
    $ truncate --size 64M pflash.img