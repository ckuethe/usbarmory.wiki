* cpu governors
  * cpuidle
  * cpufreq - [kernel documentation](https://www.kernel.org/doc/Documentation/cpu-freq/user-guide.txt) suggests that cpufreq is unsupported, but [CPUFREQ_DT works](https://github.com/inversepath/usbarmory/commit/66e47a83f867ae99d33e301f0626529472587c3f)
* over-/under-clocking?
  * u-boot setup?
  * something that linux can do?
  * might to be something uboot does
* hibernate/resume to disk?
  * https://wiki.archlinux.org/index.php/Suspend_and_hibernate
  * http://elinux.org/ARM_Hibernation
  * http://elinux.org/Suspend_To_Disk_For_ARM
  * http://www.spinics.net/lists/arm-kernel/msg125975.html
  * https://www.kernel.org/doc/Documentation/power/basic-pm-debugging.txt
  * https://wiki.debian.org/Suspend
  * https://wiki.ubuntu.com/DebuggingKernelHibernate
 

Short version: hibernate and resume work, but the MMC controller is initialized after the power management framework. With patched init scripts it is possible to resume fairly early in the boot process. Still investigating how to make MMC initialize sooner.