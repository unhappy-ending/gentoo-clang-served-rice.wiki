# Configure phase failures

## Failures from USE flag settings
* `kde-apps/kio-extras` configure phase fails with `USE="-X"`
* `kde-frameworks/kinit` configure phase fails with `USE="-X"`
* `kde-frameworks/kio` configure phase fails with `USE="-X"`
* `kde-plasma/libksysguard` configure phase fails with `USE="-X"`
* `kde-plasma/plasma-pa` configure phase fails with `media-sound/pulseaudio[-glib]`

# Compile phase failures

## Failures from USE flag settings
* `sys-devel/bc` compile phase fails with `USE="libedit"`

## Failures from missing dependencies
* `sys-devel/elftoolchain` compile phase requires `sys-apps/groff`

# Test phase failures

## Failures from USE flag settings
* `app-crypt/gcr` test phase fails with `app-cypt/gnupg[-bzip2] `
* `dev-libs/gmp` test phase fails with `USE="cxx"`
* `dev-libs/libpcre2` test phase fails with `USE="jit"`
* `dev-libs/openssl` test phase fails with `USE="-weak-ssl-ciphers"`
* `dev-python/six` test phase fails with `dev-lang/python[-gdbm]`
* `dev-vcs/git` test phase fails with `USE="-iconv"`
* `net-misc/wget` test phase fails with `USE="-ipv6"`

## Failures from missing dependencies
* `app-text/htmltidy` test phase requires `dev-ruby/thor`
* `dev-libs/gobject-introspection` test phase requires `dev-python/markdown`
* `dev-python/pillow` test phase requires `sys-libs/zlib`
* `dev-python/pycurl` test phase requires `dev-python/bottle`
* `dev-python/pygobject` test phase requires `dev-python/pycairo`
* `dev-ruby/mini_portile` test phase requires `dev-ruby/thor`
* `sys-fs/fuse` test phase requires `app-misc/hello`
* `sys-devel/elftoolchain` test phase requires `sys-apps/groff`
* `sys-libs/libblockdev` test phase requires `app-admin/sudo`

# Packages failing tests

## Less with Clang
* `dev-cpp/tbb` not reported

## More with Clang
* `dev-libs/elfutils` not reported

## Only with Clang
* `dev-cpp/gtest` not reported
* `dev-libs/double-conversion` not reported
* `dev-libs/libfmt` not reported

## Unrelated to Clang
* `app-arch/gzip` not reported
* `app-crypt/gcr` not reported
* `app-crypt/libsecret` not reported
* `app-portage/gemato` not reported
* `app-shells/fish` not reported
* `app-text/docbook-xsl-stylesheets` not reported
* `dev-cpp/tbb` not reported
* `dev-libs/newt` not reported