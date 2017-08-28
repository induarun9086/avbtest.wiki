# Beaglebone AVB Stack

This Wiki provides all the details regarding the AVB (Audio Video Bridging) Stack (i.e. a collection of software running in different layers to make the full functionality). It was developed on the Beaglebone black platform as part of the GSoC (Google Summer of Code) in the Beagleboard community.

## Table of Contents

* _[[Introduction|Home#Introduction]]_
* _[[gPTP demon|1. gPTP demon]]_
* _[[AVB Virtual ALSA driver|2. AVB Virtual ALSA driver]]_
* _[[Build Instructions|3. Build Instructions]]_
* _[[Test Application|4. Test Application]]_
* _[[Demo|5. Demo]]_
* _[[Future Work|6. Future Work]]_
* _[[References|Home#References]]_

## Introduction

The AVB Stack is a collection of the following software 

* gPTPd: <https://github.com/induarun9086/gPTPd>
* AVB ALSA Virtual Driver: <https://github.com/induarun9086/beagleboard-linux/>    
  (sound/driver/avb.c @4.4)

which in turn implement the following AVB protocols

* _Generalized Precision Time Protocol (gPTP)_
* _Multiple Stream Reservation Protocol (MSRP)_
* _Audio Video Transfer Protocol (AVTP)_

This test application demonstrates how the different components can be used to execute AVB streaming.

## References
