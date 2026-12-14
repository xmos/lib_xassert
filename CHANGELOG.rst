lib_xassert change log
======================

5.1.1
-----

  * CHANGED: Documentation explains what xassert units are for, use alongside
    ``assert.h`` and the optional ``xassert_conf.h`` header.
  * CHANGED: Tests run through Pyxsim from test_support.

5.1.0
-----

  * ADDED:   Support for building and testing on XS and VX architectures.
  * ADDED:   C assertion tests while retaining XC compatibility tests on XS.
  * FIXED:   Keep ordinary and timing assertion enable controls independent.
  * ADDED:   C and XC regression tests for global and per-unit assertion
    controls.
  * CHANGED: Use lib_basix for portable trap, printing and timer support.
  * FIXED:   Namespace the timing assertion's internal unsafe qualifier macro to
    avoid collisions with headers using UNSAFE (issue #69).

  * Changes to dependencies:

    - lib_basix: Added dependency 0.1.1

5.0.0
-----

  * ADDED:   Timing based assert system
  * CHANGED: Replaced xassert.xc with xassert.c for better toolchain
    compatibility

4.3.3
-----

  * CHANGED:  Updated UNUSED() macro and added UNUSED_REF() macro to suppress
    compiler warnings for unused variables and unused references

4.3.2
-----

  * FIXED:  Build warnings (when built with -Wextra)

4.3.1
-----

  * CHANGED: Documentation updates

4.3.0
-----

  * CHANGED: Build examples and tests using XCommon CMake instead of XCommon
  * CHANGED: Run tests using pytest

4.2.0
-----

  * ADDED:  Support for XCommon CMake build system

4.1.0
-----

  * CHANGED: Use XMOS Public Licence Version 1

4.0.2
-----

  * REMOVED: not necessary cpanfile

4.0.1
-----

  * CHANGED: Pin Python package versions

4.0.0
-----

  * CHANGED: Build files updated to support new "xcommon" behaviour in xwaf.

3.0.1
-----

  * CHANGED: Correct dates in LICENSE.txt files

3.0.0
-----

  * CHANGED: Renamed DEBUG_UNIT to XASSERT_UNIT to prevent conflict with
    lib_logging

2.0.1
-----

  * CHANGED: Update to source code license and copyright

2.0.0
-----

  * CHANGED: Restructured library

