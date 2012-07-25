Supported Systems
=================

Galois does its primary HaLVM development work on 64-bit PAE Fedora 16 and 17-based machines. When possible, we use slightly modified versions of the stock Fedora Xen installation as our base system.

The HaLVM has previously supported Xen versions 3.4 and older versions of Fedora. Furthermore, there was (at some point) testing against versions of Ubuntu. We have not tested against any of these cases in quite some time, however, and so you may experience some issues. If you succeed in building it for any of these platforms, however, please [let us know](mailto:halvm@galois.com), so we can update this page! 

Finally, the HaLVM supports only one virtual CPU per HaLVM instance. If you're interested in allowing multiple virtual CPUs per instance, please let us know. This is a feature that has been waiting many years to happen, and we'd love to find some active, interested customers or developers.

Potentially Useful Xen Modifications
------------------------------------

When developing HaLVMs inside Galois, we make two small-in-text but drastic-in-effect changes to Xen. These changes make it much easier for us to develop HaLVMs, at the expense of slowing the system down in one case and throwing out a whole security mechanism in another.

Turn On The Verbose Flag
------------------------

Firstly, when building Xen, we turn on the `verbose` flag. We usually do this by simply modifying the file `xen/Rules.mk` to change `verbose ?= n` to `verbose ?= y`; but you can do this in several possible ways depending on your preferences (for example, `make debug=y` in the root directory would probably suffice).

We suspect that this slows the kernel down, but we haven't done any testing to confirm or quantify this.

If you want to work with Fedora, it is usually best to utilize Fedora's most recent version of Xen. To do so, use the `yumdownloader` tool with the `--source` option to get the source RPM for Xen and friends. You can then modify the `xen.spec` file included to pass the correct options to the build process. For example, you can use this to have the build process pass "VERBOSE=y" to the build process. Then rebuild the RPM and install it as per normal.

Turn Off Domain-Number-Based Security
-------------------------------------

  > DO NOT DO THIS IF YOU HAVE ANYTHING CRITICAL ON YOUR MACHINE. YOU ARE DISABLING KEY SECURITY PROTECTIONS.

We typically develop on machines that have no data on them besides what we're working on, that are well-protected by firewalls (or disconnected entirely), that only the developers have access to. Thus, if security is breached, we do not lose very much data. You should only do this if you are in a similar situation, or if you have developed a very strong XSM policy to make up for the security breach we are going to suggest.

Our second typical patch is to the file `xen/include/xen/sched.h`, in which we redefine the macro `IS_PRIV` as follows:

> \#define IS_PRIV(_d) (1)

Essentially stating that every domain is a privileged domain, thus turning off domain-number-based privilege checks.

  > **AGAIN: THIS IS A MAJOR SECURITY RISK. DO NOT DO THIS UNLESS YOU ARE FULLY AWARE OF THE CONSEQUENCES AND ACCCEPT ALL RESPONSIBILITY FOR DOING SO.**