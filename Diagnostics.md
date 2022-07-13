Diagnostics are important for finding misbehaving code or user settings that break things. These should be added **after** you've already defined your CFLAGS, CXXFLAGS, and LDFLAGS. Diagnostic flags are manually duplicated in CXXFLAGS instead of carrying them over from CFLAGS because `-Werror=implicit-function-declaration` shouldn't be used when compiling C++ code.

# CFLAGS

### -fdiagnostics-color=always

### -frecord-gcc-switches

### -Wall

### -Werror=format-security

### -Werror=implicit-function-declaration

### -Werror=incompatible-library-redeclaration

### -Werror=odr

### -Wextra

# CXXFLAGS

### -fdiagnostics-color=always

### -frecord-gcc-switches

### -Wall

### -Werror=format-security

### -Werror=incompatible-library-redeclaration

### -Werror=odr

### -Wextra

# LDFLAGS

### -Wl,--defsym=__gentoo_check_ldflags__=0
