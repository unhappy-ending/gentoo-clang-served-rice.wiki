## Test failures from USE flag settings:
* `dev-libs/gmp` test phase fails with USE="cxx"
* `dev-libs/libpcre2` test phase fails with USE="jit"

## Test failures from missing dependencies:
* `dev-python/pillow` test phase requires sys-libs/zlib
* `dev-python/pygobject` test phase requires dev-python/pycairo
* `sys-devel/elftoolchain` test phase requires sys-apps/groff
