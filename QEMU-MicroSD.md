This looks a lot like [[Manual Build]]. Build [[QEMU uBoot]] and [[QEMU Kernel]] first...

    $ truncate --size 1G Q_sbarmory.img
    $ losetup --find --show Q_sbarmory.img # assuming this returns "/dev/loop0"
    $ parted /dev/loop0 --script mklabel msdos
    $ parted /dev/loop0 --script mkpart primary fat32 2M 30M
    $ parted /dev/loop0 --script mkpart primary ext4 32M 100%
    $ mkfs.vfat /dev/loop0p1
    $ mkfs.ext4 /dev/loop0p2
    $ mount /dev/loop0p2 /mnt
    $ mkdir /mnt/boot
    $ mount /dev/loop0p1 /mnt/boot/
    $ qemu-debootstrap --arch=armhf wheezy /mnt https://mirrors.kernel.org/debian/
    $ rsync -rv /tmp/linux-trustzone/ /mnt
    $ umount /mnt/boot
    $ umount /mnt
    $ cp /tmp/linux-trustzone/boot/uboot.bin pflash_0.img
    $ truncate --size 64M pflash_0.img
    $ truncate --size 64M pflash_1.img