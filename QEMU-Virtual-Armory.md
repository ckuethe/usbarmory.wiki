##Introduction

It is often useful to have a test environment independent of hardware. This environment is based on a Versatile Express board with a Cortex-A9 cpu; this hardware was chosen for [[Trustzone]] support in [[QEMU-tz|TrustZone]] which requires either and A9 or A15, and Versatile Express with A9 support in [[uBoot]]. This should provide a low risk way to test [[Secure Boot]], for example.

## Procedure

* Build [[QEMU-uBoot]] (
* Build [[QEMU-Kernel]]
* Build [[QEMU-TrustZone]]
* 

## References
* http://elinux.org/Virtual_Development_Board
* http://stackoverflow.com/questions/26203514/qemu-flash-boot-up-does-not-work
* http://www.contrib.andrew.cmu.edu/~acrichto/qemu.html
* https://balau82.wordpress.com/2010/04/12/booting-linux-with-u-boot-on-qemu-arm/