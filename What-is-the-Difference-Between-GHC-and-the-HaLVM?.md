For those interested in developing the HaLVM itself  -- rather than developing a unikernel based on the HaLVM -- it may be useful to familiarize oneself with the way the HaLVM is actually structured. (If you're in the other camp -- trying to build a unikernel -- then let me suggest you skip this whole section, as none of it will likely to be useful.)

At its core, the HaLVM is a version of GHC built for a funny environment in a funny way, plus a bunch of libraries. As it has grown over time, the actual number of changes to GHC proper have been declining, and we hope to continue this process as we move forward. Thus, the "version of GHC" bit is actually not that interesting: a few bits of code are commented out, and some deep magic in the threaded runtime is swapped out. The actual interesting bits are the "funny environment", the "built in a funny way", and the "plus a bunch of libraries." Let us discuss each of them, in turn.

## Built For A Funny Environment

Normally, when one builds GHC, one uses the standard GNU build process: run `configure`, `make`, and `make install`. If you're fancy, you might change one of the arguments to `configure`, or you might have discovered GHC's `build.mk` file and tweaked one of the options there. But, generally: `configure`, `make`, and `make install`. This process builds you a nice, fresh version of GHC that runs on the operating system and processor that you built it on. In other words, you are _build_ing a compiler that will run on a _host_ system and generate code for a _target_ machine, where the build, host, and target machines are identical. Many people refer to this as a _native_ compiler, or more commonly, "not one of those pain in the read cross compilers."

The HaLVM is a cross-compiler. While you build it on a 32-bit or 64-bit Intel Linux system, and the tools run on a 32-bit or 64-bit Intel Linux system, the HaLVM tools actually target a 32-bit or 64-bit Intel _Xen_ system. In other words, _build_ and _host_, but the _target_ is different.

Those of you who have done any cross compiling will be familiar with some of the annoyances of doing so. Instead of calling `gcc`, for example, you have to call `arm-linux-gnueabi-gcc` and then be very careful finding your include files and libraries.

GHC makes this effort a little more difficult that GCC, because GHC is only sort-of, kind-of designed to support cross-compilers. Fortunately, though, the system that we're building for (_target_) is very, very close to the system that we're going to be running the tools on (_host_), which makes our lives much easier. Because they're so similar, we actually use the same compilers and tools we would have used if we were building a _native_ compiler. What we change, though, is the header files the system uses, and the very core starting objects that make things go.

### Header Files

First, we have to define our own header files, so that we properly generate code for Xen rather than for Linux. If you're curious, these files can be in [our minimal version of `libc`](https://github.com/GaloisInc/minlibc/tree/6aa83b701308019506732c6a1ae1bde7815550a1/include) or in [the adaptation code](https://github.com/GaloisInc/halvm-ghc/tree/halvm/rts/xen/include), including in our GHC branch, that we will talk about shortly.

These header file ensure that the structure sizes, capabilities, etc., found by GHC and GCC match the versions that will be around when the unikernel runs on "bare metal." If we did not include them (and the very important `-nostdlib` and `-nostdinc` flags), then we might accidentally mix details of the Linux system that the tools are running on with details of the Xen system we want to build for, making nobody happy.

### Core Starting Objects

Similarly, there are some core objects that we want to make sure are around: the equivalents of C's `libc`, `libm`, and `crt0.o`. Most people are familiar with the first two: they're the built-in C and math libraries used by most C programs. In the case of the HaLVM, we have to build special versions of these libraries that support the impoverished environnment in which the HaLVM lives. Fortunately, we were able to borrow implementations of these from other sources: we borrow our `libm` module from the [Julia](http://github.com/JuliaLang) project (look for it in the main HaLVM repo under [src/openlibm]), and borrow [Galois's own minimal `libc` implementation](http://github.com/GaloisInc/minlibc) (look for it in the HaLVM's GHC fork, under [rts/minlibc](https://github.com/GaloisInc/halvm-ghc/tree/halvm/rts).

Both of these libraries are built as part of building the HaLVM. Is there a particularly good reason that one is in the main HaLVM repository and the other in the HaLVM/GHC repository? No, not really. We could perhaps make up a _post hoc_ explanation -- something about it being easier to make the paths work out -- but the truth is, there is no particular thought behind that decision. In fact, moving `minlibc` out of the `halvm-ghc` tree might be a good project for an aspiring HaLVM engineer. (We would move that direction to continue our minimization of the differences between the `halvm-ghc` tree and mainline `ghc`.)

Finally, many C programmers have bounced off `crt0.o`, if only to the point at which they recognize that if they see that filename, something has gone horribly wrong in their build scripts. But to skip a lot of detail, `crt0.o` is a small object file that sets up your C program to run. Any initialization required by your operating system, for example, is run in that file before it calls your system's `main`.

The HaLVM doesn't have `crt0.o`. Instead, it has a whole bunch of files in [halvm-ghc/rts/xen](https://github.com/GaloisInc/halvm-ghc/tree/halvm/rts/xen). These files are the ones responsible for bridging the services and capabilities that Xen provides to the services and capabilities that the GHC runtime expects. Perhaps the most direct comparison to `crt0.o` is the file [halvm-ghc/rts/xen/entryexit.c](https://github.com/GaloisInc/halvm-ghc/blob/halvm/rts/xen/entryexit.c), which is how a HaLVM boots and starts your unikernel. The other files in that tree are there to, for example, implement timers, clocks, interrupts, and similarly necessary things.

## Built in a Funny Way

## With a Bunch of Libraries

