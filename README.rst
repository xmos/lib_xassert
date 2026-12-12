:orphan:

###############################
lib_xassert: Assertions library
###############################

:vendor: XMOS
:version: 5.1.0
:scope: General Use
:description: Lightweight assertions library
:category: General purpose
:keywords: Debug
:devices: xcore.ai, xcore-200

*******
Summary
*******

This library provides a lightweight and flexible replacement for the standard C header ``assert.h``.

``lib_xassert`` lets an application choose which checks it carries. Source files can be
grouped into an `xassert unit`, typically one per library or subsystem, and assertions and
their debug messages can be enabled or disabled for each unit.

********
Features
********

* Low memory usage
* Ability to enable or disable various features via compile time defines
* Timing assertion system to check that code executes within a specified time limit
* Support for XS and VX architectures
* C and C++ support, with XC compatibility on XS

************
Known issues
************

* Timing assertion APIs currently use translation-unit-local static state and are not thread safe;
    xassert_timing_start()/xassert_timing_end() must be used within the same source file and from a
    single thread (#64)

****************
Development repo
****************

* `lib_xassert <https://www.github.com/xmos/lib_xassert>`_ (https://www.github.com/xmos/lib_xassert)

**************
Required tools
**************

* XMOS XTC Tools: 15.3.1

*********************************
Required libraries (dependencies)
*********************************

* `lib_basix <https://www.github.com/xmos/lib_basix>`_ (https://www.github.com/xmos/lib_basix)

*************************
Related application notes
*************************

* None

*******
Support
*******

This package is supported by XMOS Ltd. Issues can be raised against the software at
`www.xmos.com/support <https://www.xmos.com/support>`_ or using GitHub `issues <https://github.com/xmos/lib_xassert/issues>`_.
