## Compile qemu-trustzone
    $ git clone git://git.linaro.org/people/greg.bellows/qemu.git --branch qemutz qemutz-git
    $ cd qemutz-git
    $ ./configure --target-list=arm-softmmu --enable-seccomp --extra-ldflags="-fPIC" --extra-cflags="-fPIC"
    $ make -j4
    $ cp arm-softmmu/qemu-system-arm ~/bin/qemu-system-arm-trustzone

## Test qemu without trustzone
    $ ~/bin/qemu-system-arm-trustzone -kernel $PATH_TO_KERNEL/zImage -M vexpress-a9 -dtb PATH_TO_DTB/vexpress-v2p-ca15-tc1.dtb -m 1024 -append 'console=ttyAMA0,38400n8' -serial stdio -initrd $PATH_TO_INITRD/initrd.img

## Test qemu with trustzone
    $ ~/bin/qemu-system-arm-trustzone -bios $PATH_TO_IMAGE/image -M vexpress-a15 -cpu cortex-a15 -m 1024 -append 'console=ttyAMA0,38400n8' -serial stdio

See also [[TrustZone]]