---
layout: book
title: NVIDIA graphics
section: 4.15
---

Besides the usual kernel+Mesa stack that is usually used for GPUs of all
vendors, it is possible to experimentally use the proprietary NVIDIA drivers
on Chimera.

The current stable and legacy branches are available, which currently means
the 620 driver and the 580 driver.

The 580 driver can be used for all current GPUs as well as older GPUs from
the Maxwell and Pascal generations (GTX 700, 900, and 1000 series).

The 620 driver only supports the Turing generation onwards, which means GTX 1600
series, RTX 2000 series, and newer.

## Preparation

Make sure you have the `user` repository enabled:

```
# apk add chimera-repo-user
# apk update
```

The driver requires a patched musl variant that loosens some of the restrictions
usually placed on libraries. It is called `musl-nvidia` and is pulled in by
default by the driver. Non-default libc versions need a safety override:

```
# apk add --virtual musl-safety-override
```

Then install the patched libc:

```
# apk add musl-nvidia
```

The driver itself has its own override too due to its experimental status:

```
# apk add --virtual nvidia-safety-override
```

## Installing the driver

Since installing the driver involves the packaging compiling the kernel module
from source, begin by installing the appropriate development headers for your
kernel, unless you will be managing this manually by hand, such as with a custom
kernel.

Choose one of the following based on the kernel you are using:

```
# apk add linux-stable-devel
# apk add linux-lts-devel
```

Now you can choose the driver to install. To install the latest available
driver and keep it the latest even as new series get released, you can install
the `nvidia` virtual package:

```
# apk add nvidia
```

This is particularly if your hardware is recent and isn't to be deprecated.
If you wish to install a specific series, you can use one of the following
instead:

```
# apk add nvidia620
# apk add nvidia580
```

Using the full package will pull in kernel sources (and associated toolchain
dependencies for compilation) which will be built using Chimera's CKMS
framework.

Once the driver has successfully installed, reboot and it should work.

### Container deployments

For Chimera containers that require graphics userland on host systems with
pre-existing NVIDIA stack, you can install only the libraries, which need
to match the host driver.

For instance one of the following:

```
# apk add nvidia-libs
# apk add nvidia620-libs
# apk add nvidia580-libs
```
