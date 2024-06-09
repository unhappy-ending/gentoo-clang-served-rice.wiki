Using Clang and the LLVM toolchain system wide in Gentoo is experimental. It's been possible to use the toolchain for many years, however there isn't a lot of in depth information for it. The Gentoo Wiki itself is great for getting started and should be read before trying to tackle the enormous hurdle of using Clang system wide, especially when serving an extra side of rice. Unfortunately, there's a lot of stuff outside the scope of the Gentoo Wiki to cover, such as optimization flags unique to Clang.


***


**Gentoo defaults:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283736`


**-fdata-sections:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283736`

**-ffunction-sections:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283736`

**-Wl,--gc-sections:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283344` -1.00%

**-Wl,--icf=all:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 263176` -1.08%

**-Wl,-O2:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283464` -1.00%

**-fdata-sections -Wl,--gc-sections**: \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 283240` -1.00%

**-ffunction-sections -Wl,--gc-sections:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 273920` -1.04%

**-fdata-sections -ffunction-sections -Wl,--gc-sections:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 273768` -1.04%

**-fdata-sections -ffunction-sections -Wl,--gc-sections -Wl,--icf=all:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 253128` -1.12%

**-fdata-sections -ffunction-sections -Wl,--gc-sections -Wl,--icf=all -Wl,-O2:** \
&nbsp;&nbsp;&nbsp;&nbsp;`stat /usr/bin/ninja-reference` \
&nbsp;&nbsp;&nbsp;&nbsp;`Size: 252952` -1.12%