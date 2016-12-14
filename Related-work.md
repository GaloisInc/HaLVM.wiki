### House
[House](http://web.cecs.pdx.edu/~apt/icfp05.pdf)[1] is an earlier try to build an OS with Haskell. Here is a incomplete comparison between House and HaLVM:

* HaLVM is in active development and supports GHC 7.8.3, while House is a little outdated. The Lighthouse project is done in 2010 and used GHC 6.8.2 version. And you can also get a 2009 version of House which has Gadgets support in GitHub.
* HaLVM is more "lightweight" and more hardware-compatible since it is built on Xen. House is much more heavier with a bunch of C code and bare-metal supporting code.
* HaLVM is another example (see MirageOS) of the concept "Library OS", which House is more like an complete traditional OS. For example, House should take care of paging but HaLVM doesn't have to.
* HaLVM is more for real-purpose usage while House is more academic. HaLVM doesn't even have a paper for it. (But some academic projects [FIXME] built itself on top of HaLVM)

[1] Thomas Hallgren, Mark P. Jones, Rebekah Leslie, and Andrew Tolmach. 2005. _A principled approach to operating system construction in Haskell_. In Proceedings of the tenth ACM SIGPLAN international conference on Functional programming (ICFP '05).