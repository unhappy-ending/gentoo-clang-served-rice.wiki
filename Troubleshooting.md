# Compile phase failures from USE settings
* `sys-devel/bc` compile phase fails with USE="libedit"

# Compile phase failures from missing dependencies
* `sys-devel/elftoolchain` compile phase requires sys-apps/groff

# Test failures from USE flag settings:
* `app-crypt/gcr` test phase fails with app-cypt/gnupg[-bzip2] 
* `dev-libs/gmp` test phase fails with USE="cxx"
* `dev-libs/libpcre2` test phase fails with USE="jit"
* `dev-python/six` test phase fails with dev-lang/python[-gdbm]
* `dev-vcs/git` test phase fails with USE="-iconv"

# Test failures from missing dependencies:
* `app-text/htmltidy` test phase requires dev-ruby/thor
* `dev-python/pillow` test phase requires sys-libs/zlib
* `dev-python/pycurl` test phase requires dev-python/bottle
* `dev-python/pygobject` test phase requires dev-python/pycairo
* `dev-ruby/mini_portile` test phase requires dev-ruby/thor
* `sys-fs/fuse` test phase requires app-misc/hello
* `sys-devel/elftoolchain` test phase requires sys-apps/groff
