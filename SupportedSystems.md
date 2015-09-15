# Supported Systems

Galois does its primary HaLVM development work on Fedora.

Typically, you can expect that we're using 64-bit machines running either the latest version of Fedora or the version prior. For example, we're only now (Jan 1st, 2015) beginning to switch over to Fedora 21 from Fedora 20.

We also have build slaves running builds for these (Fedora RELEASE and RELEASE-1), for 32-bit PAE Fedora systems (RELEASE and RELEASE-1), and for whatever Ubuntu LTS is most recent. However, these only do build testing, not actual testing.

Every once and awhile, we'll also do a test or three on Arch. Usually it's when someone reminds us to do it, though, or files a bug.

## Multi-CPU Systems

HaLVMs will now support multiple virtual processors if provided them and if you compile with the `-threaded` flag. The latter will require changes to your build scripts or cabal files. The former simply requires a change to your config file, along these lines:

     vcpus = 4

I should also note that the `-threaded` flag makes some IO-bound HaLVMs run faster, even when used with a single virtual CPU.

## Potentially Useful Xen Modifications

When developing HaLVMs inside Galois, we make two small-in-text but drastic-in-effect changes to Xen. These changes make it much easier for us to develop HaLVMs, at the expense of slowing the system down in one case and throwing out a whole security mechanism in another.

### Turn On The Verbose Flag

Firstly, when building Xen, we turn on the `verbose` flag. We usually do this by simply modifying the file `xen/Rules.mk` to change `verbose ?= n` to `verbose ?= y`; but you can do this in several possible ways depending on your preferences (for example, `make debug=y` in the root directory would probably suffice).

We suspect that this slows the kernel down, but we haven't done any testing to confirm or quantify this.

If you want to work with Fedora, then we have a yum repository all set up and ready to go for you. If you are viewing this wiki page on your development machine, you should be able to [click here for Fedora 20](http://www.galois.com/~awick/halvm-fedora/20/halvm-yum-repo-20-1.fc20.src.rpm) or [click here for Fedora 21](http://www.galois.com/~awick/halvm-fedora/21/halvm-yum-repo-21-1.fc21.src.rpm). Otherwise, you can download and install the package from the command line, as follows:

For Fedora 20:

     wget http://www.galois.com/~awick/halvm-fedora/20/halvm-yum-repo-20-1.fc20.src.rpm
     yum install halvm-yum-repo-20-1.fc20.src.rpm

For Fedora 21:

     wget http://www.galois.com/~awick/halvm-fedora/21/halvm-yum-repo-21-1.fc21.src.rpm
     yum install halvm-yum-repo-20-1.fc21.src.rpm

Then run `yum update` and `yum install halvm-xen halvm-xen-devel`. Eventually we should probably put pre-packaged versions of the HALVM, there.

For those not using Fedora, then all you need to do is add 'verbose=y' to whatever make command your packaging system uses.

### ... And then make it do something.

Once you've built a version of Xen with the verbose flag on, you then actually have to tell Xen to push data out in a way that you can reach it. If you're using a version of Xen prior to Fedora 21 / Xen 4.4, then you need to add the following line to `/etc/default/grub`:

     GRUB_CMDLINE_XEN="console_to_ring"

If you're using Fedora 21 / Xen 4.4.1+, then you need to add this line to `/etc/default/grub`:

     GRUB_CMDLINE_XEN="console_to_ring loglvl=all guest_loglvl=all"

Then regenerate your grub configuration. Typically, this is the command you want, but consult your operating system's documentation to be sure:

     % grub2-mkconfig -o /boot/grub2/grub.cfg
 
Once rebooted, you'll now have a version of Xen that's much handier for debugging. Using the HaLVM function `writeDebugConsole` will do a (mostly) buffer-free write to an internal log, which you can access via the Xen command:

     % sudo xl dmesg

One way to verify that you have done all the preceding steps correctly is to run a HaLVM; somewhere in the output, you should see something like this:

     (d99) Starting 1-CPU HaLVM
