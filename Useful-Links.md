### Official development repos
* HaLVM [Main repo](https://github.com/GaloisInc/HaLVM)
* HaLVM [GHC repo](https://github.com/GaloisInc/halvm-ghc)
* HaLVM [GHC's `base` boot-package](https://github.com/GaloisInc/halvm-base)
* [MiniLibC repo](https://github.com/GaloisInc/minlibc)
* [HaLFS repo](https://github.com/GaloisInc/halfs)
* [network-hans](https://github.com/GaloisInc/network-hans), some interfaces for networking
* [HaNS network stack](https://github.com/GaloisInc/HaNS)

### Pre-built Resource (NO LONGER MAINTAINED, SORRY!)
* [A complete fedora virtual box image with compiled development environment](https://goo.gl/jHuKqM)
    + size: 4GB
    + username: root
    + password: 123
    + if debug message is not working correctly, you should change the `/etc/default/grub`, in which there "GRUB_CMDLINE_XEN"­ option line should be corrected to `GRUB_CMDLINE_XEN="­loglvl=all guest_loglvl=all sync_console console_to_ring"`. After that, `grub2-mkconfig -o /boot/grub2/grub.cfg` and `reboot` will be fine

### Knowledge base
* [Official wiki on GitHub](https://github.com/GaloisInc/HaLVM/wiki)
* [Slide about HaLVM in 2012](http://www.slideshare.net/xen_com_mgr/the-halvm-a-simple-platform-for-simple-platforms)
* [Another slide in 2007](http://cps-vo.org/file/2341/download/29881)
* [A talk by acw in Sept. 2015](http://www.thestrangeloop.com/2015/an-introduction-to-unikernels-with-the-halvm.html)
* [A stub page on Xen Project's website](http://www.xenproject.org/directory/project-members/projects/91-the-haskell-lightweight-virtual-machine-halvm.html)
* [Paper about Library OS](http://queue.acm.org/detail.cfm?id=2566628)
* [One comprehensive slide about library OS, in 2015](http://www.socallinuxexpo.org/sites/default/files/presentations/SCALE13X-Next%20Generation%20Cloud-Rise%20of%20the%20Unikernel-1_2.pdf)
* [Some source notes about HaLVM Core](https://github.com/hackern/halvm-dev-docs)

### Some RFC-level repos for HaLVM
* Build system based on KitchenCI, [repo](https://github.com/dje/halvm-test)
* Some simple scripts to boot HaLVM on EC2 [repo](https://github.com/AFDudley/ec2-halvm)
* FAT32 file system, [repo](https://github.com/thumphries/halvm-fat32)
* Archlinux HaLVM Installation in a Docker Container, [repo](https://github.com/sheyll/halvm_archlinux_docker)
* [Hackern, a student project in 2015](https://github.com/hackern), including some prototyping, experimental code on building things with HaLVM

### Community
* HaLVM [developer maillist](http://community.galois.com/mailman/listinfo/halvm-devel)

### Other resource
* [Galois' rpm repo for HaLVM](http://www.galois.com/~awick/halvm-fedora)