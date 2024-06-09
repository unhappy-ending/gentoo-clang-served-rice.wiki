Using Clang and the LLVM toolchain system wide in Gentoo is experimental. It's been possible to use the toolchain for many years, however there isn't a lot of in depth information for it. The Gentoo Wiki itself is great for getting started and should be read before trying to tackle the enormous hurdle of using Clang system wide, especially when serving an extra side of rice. Unfortunately, there's a lot of stuff outside the scope of the Gentoo Wiki to cover, such as optimization flags unique to Clang.


***


### **Gentoo defaults:**

`stat /usr/bin/ninja-reference` \
`Size: 283736`


### **-fdata-sections:**

`stat /usr/bin/ninja-reference` \
`Size: 283736`

### **-ffunction-sections:**

`stat /usr/bin/ninja-reference` \
`Size: 283736`

### **-Wl,--gc-sections:**

`stat /usr/bin/ninja-reference` \
`Size: 283344`
_Decrease of 1.00%_

### **-Wl,--icf=all:**

`stat /usr/bin/ninja-reference` \
`Size: 263176`
_Decrease of 1.08%_

### **-Wl,-O2:**

`stat /usr/bin/ninja-reference` \
`Size: 283464`
_Decrease of 1.00%_

### **-fdata-sections -Wl,--gc-sections**:

`stat /usr/bin/ninja-reference` \
`Size: 283240`
_Decrease of 1.00%_

### **-ffunction-sections -Wl,--gc-sections:**

`stat /usr/bin/ninja-reference` \
`Size: 273920`
_Decrease of 1.04%_

### **-fdata-sections -ffunction-sections -Wl,--gc-sections:**

`stat /usr/bin/ninja-reference` \
`Size: 273768`
_Decrease of 1.04%_

### **-fdata-sections -ffunction-sections -Wl,--gc-sections -Wl,--icf=all:**

`stat /usr/bin/ninja-reference` \
`Size: 253128`
_Decrease of 1.12%_

### **-fdata-sections -ffunction-sections -Wl,--gc-sections -Wl,--icf=all -Wl,-O2:**

`stat /usr/bin/ninja-reference` \
`Size: 252952`
_Decrease of 1.12%_