## Test failures from USE flag settings:
* `dev-libs/gmp` test phase fails with USE="cxx"
* `dev-libs/libpcre2` test phase fails with USE="jit"

## Test failures from missing dependencies:
* `app-text/htmltidy` test phase requires dev-ruby/thor
* `dev-python/pillow` test phase requires sys-libs/zlib
* `dev-python/pycurl` test phase requires dev-python/bottle
* `dev-python/pygobject` test phase requires dev-python/pycairo
* `dev-python/six` test phase requires dev-lang/python[gdbm]
* `dev-ruby/mini_portile` test phase requires dev-ruby/thor
* `sys-devel/elftoolchain` test phase requires sys-apps/groff
