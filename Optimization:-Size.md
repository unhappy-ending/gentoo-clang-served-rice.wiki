This is Gentoo's default compiler settings and what the following examples will be tested against when using the LLVM profile. `dev-build/cmake` and `dev-build/ninja` are being used as test subjects for their minimal usage of developer set *FLAGS and being coded in C++ for de-virtualization testing.

**-O2 -pipe -Wl,-O1 -Wl,--as-needed -Wl,-z,pack-relative-relocs** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8375264`

&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283736`

### Code generation

The following examples show how code generation flags can change a program's size during compile and link time.

**-fdata-sections** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8375168` -0.01%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283736` 0.00%

**-ffunction-sections** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8375280` +0.01%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283736` 0.00%

**-Wl,--gc-sections** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8357120` -0.22%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283344` -0.13%

**-Wl,--icf=all** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8019008` -4.25%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 263176` -7.25%

**-Wl,-O2** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8359632` -0.19%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283464` -0.10%

**-fdata-sections -Wl,--gc-sections** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8343072` -0.38%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283240` -0.17%

**-ffunction-sections -Wl,--gc-sections** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8175408` -2.39%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 273920` -3.46%

**-fdata-sections -ffunction-sections -Wl,--gc-sections** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8184016` -2.28%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 273768` -3.51%

**-fdata-sections -ffunction-sections -Wl,--icf=all** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 7917680` -5.46%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 262760` -7.39%

**-fdata-sections -ffunction-sections -Wl,--gc-sections -Wl,--icf=all** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 7751248` -7.45%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 253128` -10.79%

**-fdata-sections -ffunction-sections -Wl,--gc-sections -Wl,--icf=all -Wl,-O2** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 7737568` -7.61%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 252952` -10.85%

**-Wl,--gc-sections -Wl,--icf=all -Wl,-O2** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 7992912` -4.57%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 262576` -7.46%

**-Wl,--gc-sections -Wl,--icf=all** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8006736` -4.40%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 262784` -7.38%

### Link time optimization

Passing _-flto_ has potential to reduce the size of a binary. 

**-flto** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8154144` -2.64%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 261312` -7.90%

### De-virtualization

The following applies only to C++ code.

**-fstrict-vtable-pointers** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8337136` -0.46

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 279416` -1.52%

The following examples require _-flto_ to be passed. _-fwhole-program-vtables_ being passed without _-flto_ will cause the compiler to fail with an error message. _-fvirtual-function-elimination_ requires _-fwhole-program-vtables_ but will not cause a compiler failure, it will simply be ignored with no change to the resulting binary.

**-fwhole-program-vtables** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8169040` -2.46%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 262360` -7.53%

**-fvirtual-function-elimination** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8140128` -2.81%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 260648` -8.14%

***
## Combinations

Combining the above principles can offer various methods to maximize file size reduction. It's not always possible to use all methods for all code. Try to use what works best when possible.

### Code generation + link time optimization

**-fdata-sections -ffunction-sections -flto -Wl,--gc-sections -Wl,--icf=all -Wl,-O2** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 7851360` -6.26%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 254488` -10.31%

### Link time optimization + de-virtualization

**-flto -fstrict-vtable-pointers** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8111456` -3.15%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 257408` -9.28%

**-flto -fstrict-vtable-pointers -fvirtual-function-elimination -fwhole-program-vtables** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 8087888` -3.43%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 256664` -9.54%

In these particular cases, combining link time optimization flags with code generation flags doesn't reduce the binary size more than code generation flags.

### Code generation + Link time optimization + de-virtualization

**-fdata-sections -ffunction-sections -flto -fstrict-vtable-pointers -fvirtual-function-elimination -fwhole-program-vtables -Wl,--gc-sections -Wl,--icf=all -Wl,-O2** \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/cmake` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 7792240` -6.96%

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Size: 250080` -11.86%

***
## In conclusion

Small file size savings aren't massive gains but as the OS grows larger the reduction savings also grow. Using the measured examples supplied the average percentage is a 9% size reduction. A /usr directory that's sitting at 10gb would hover around 1gb of storage space saved compared to baseline. This is also true for programs residing in memory, the smaller the footprint the more RAM available for other needs.

As storage space and RAM storage increases in size but also drop in price a 10% difference doesn't seem that impressive. People using constrained systems would have greater benefits in this case, but free space is free space so why not? 

***
# Caution! 

* It's important to note that `dev-build/ninja` will fail during the test phase when passing _-fvirtual-function-elimination -Wl,--lto-whole-program-vtables_.
* In addition, `dev-build/cmake` fails during the test phase when passing _-flto, -fforce-emit-vtables, -fvirtual-function-elimination, -fwhole-program-vtables, -Wl,--icf=all_ and the Gentoo default _-Wl,--as-needed_.

**_The flags discussed in this page are for testing purposes only. Do not enable them if you want to build and run properly, they are integral building tools!_**