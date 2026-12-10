# MPFR 4.2.2 for Tru64 UNIX V5.1B / Alpha EV56

Native build and portable development/runtime package of MPFR 4.2.2
for Tru64 UNIX V5.1B on Alpha EV56.

## Validated environment

- Physical Alpha600-class system
- Alpha EV56
- Tru64 UNIX V5.1B
- GCC 4.9.4
- GMP 6.3.0
- MPFR 4.2.2

## Build configuration

The validated configuration uses:

    --prefix=/usr/local/mpfr422
    --with-gmp=/usr/local/gmp630
    --disable-thread-safe

Compiler:

    CC=/usr/local/gcc494/bin/gcc

Compiler flags:

    CFLAGS="-O2 -mcpu=ev56 -mieee"

Linker flags:

    LDFLAGS="-L/usr/local/gmp630/lib -Wl,-rpath,/usr/local/gmp630/lib"

The complete build configuration is preserved in:

    notes/build-configuration.txt

## Tru64 compatibility findings

Two compatibility issues were identified during validation.

### C11 TLS

MPFR 4.2.2 initially detected C11 thread-local storage support with
GCC 4.9.4 and enabled thread-safe operation.

On this Tru64/Alpha environment, the resulting build showed widespread
test failures involving MPFR exception flags.

A diagnostic test of mpfr_sgn() on NaN showed:

    return value: 0
    NaN test:     true
    erange flag:  false

The MPFR implementation was taking the expected NaN path, but the
exception flag was not observed correctly.

Configuring MPFR with:

    --disable-thread-safe

eliminated these failures.

### Alpha floating-point behavior

With TLS disabled, the test suite improved to:

    TOTAL: 198
    PASS: 190
    SKIP: 3
    FAIL: 5
    ERROR: 0

The remaining five failures terminated with SIGFPE and involved native
floating-point conversion or comparison tests.

Adding the GCC Alpha option:

    -mieee

eliminated these failures.

## Test suite

Final validated result:

    TOTAL: 198
    PASS: 195
    SKIP: 3
    XFAIL: 0
    FAIL: 0
    XPASS: 0
    ERROR: 0

The three skipped tests concern Decimal64, Decimal128, or Float128
functionality unavailable in this configuration.

## Installation

The validated installation is located under:

    /usr/local/mpfr422

Installed library:

    lib/libmpfr.so.8.2.2

Runtime links:

    lib/libmpfr.so.6 -> libmpfr.so.8.2.2
    lib/libmpfr.so -> libmpfr.so.8.2.2

Development files include:

    lib/libmpfr.a
    include/mpfr.h
    include/mpf2mpfr.h

## Installed-library validation

An external program was compiled and linked against the installed
MPFR 4.2.2 and GMP 6.3.0 libraries.

Runtime versions:

    MPFR 4.2.2
    GMP 6.3.0

The test successfully calculated pi at high precision:

    3.141592653589793238462643383279502884197169399375105820974944592307816e0

This verifies compile, link, dynamic loading, and arithmetic using the
installed MPFR/GMP stack.

## Portable package

The portable development/runtime package is:

    mpfr-4.2.2-tru64-alphaev56-portable.tar.gz

It contains:

    include/mpfr.h
    include/mpf2mpfr.h
    lib/libmpfr.a
    lib/libmpfr.so -> libmpfr.so.8.2.2
    lib/libmpfr.so.6 -> libmpfr.so.8.2.2
    lib/libmpfr.so.8.2.2

GMP is not bundled in this archive.

This build requires the separately available GMP 6.3.0 runtime.

## SHA256

    5507c48dd84577625dfcca880388ca81a8faac933c5165009d324ffd24e77dc3  mpfr-4.2.2-tru64-alphaev56-portable.tar.gz

The checksum is also preserved in:

    checksums/SHA256SUMS

## License

MPFR retains its upstream copyright and license terms.

The upstream license material from the MPFR 4.2.2 source distribution
is preserved under:

    licenses/

## Purpose

This port provides a modern multiple-precision floating-point library
for native software development on Tru64 UNIX / Alpha while preserving
the existing historical operating-system environment.

## Additional Build: ES40 / Alpha EV67

MPFR 4.2.2 was also successfully built and validated
on Tru64 UNIX V5.1B running under the ES40 emulator.

### Validated Environment

- ES40 Emulator 0.95
- Alpha EV67 configuration
- Tru64 UNIX V5.1B
- GCC 4.9.4
- GMP 6.3.0
- MPFR 4.2.2
- CFLAGS: `-O2 -mcpu=ev67 -mieee -ffloat-store`

### ES40 Floating-Point Fixes

Initial testing revealed two failures involving
IEEE floating-point subnormal handling.

The ES40 developers investigated the reported
differences against physical Alpha hardware
and corrected the floating-point emulation.

Validation was performed using ES40 source
including commit `500c722a3`.

### Test Results

The complete MPFR 4.2.2 test suite passed:

TOTAL: 198
PASS: 195
SKIP: 3
FAIL: 0
ERROR: 0

Both previously problematic tests, `tget_d` and
`tset_ld`, completed successfully.

### Portable Package

`mpfr-4.2.2-tru64-alphaev67-portable.tar.gz`

Includes development headers, static and shared
libraries, and upstream license documentation.

GMP 6.3.0 is required separately.

SHA256:

`d97a9cc72a6db8c722c3d7d50dfdb5f1be0f9a9fddeb0694a56fb9fe4e454a77`

### Acknowledgements

Special thanks to the ES40 Emulator developers
for their rapid investigation and fixes to
IEEE floating-point exception handling.

These improvements enabled the complete MPFR 4.2.2
test suite to pass on the emulated Alpha system.
