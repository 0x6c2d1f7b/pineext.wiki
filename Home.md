# Welcome to the pineext wiki!

This is small and experimental buildroot external tree to build simple firmware for Pinephone. This firmware is highly experimental and requires manual partitioning of MicroSD card and supporting _vault file_ to be fully functional. Buildroot with pineext builds OOB-Comm - Out-Of-Band communication firmware with QT/QML based user interface. It utilizes One-Time-Pad for security and serves ten peer capability to communicate with speech and messaging. 

With this example you are able to experiment with small Linux firmware image instead of bloated distros and hopefully you could complement my poor QT/QML coding skills for this project.

If any questions, you can contact me with XMPP: re_theatre@5222.de or via my [web page](https://resilience-theatre.com/).

Please note that XMPP address above is NOT an email address!

## Building

Clone repositories

```
git clone https://github.com/0x6c2d1f7b/buildroot.git
git clone https://github.com/0x6c2d1f7b/pineext.git
```

Define external tree

```
export BR2_EXTERNAL=[path_to_cloned_repositories]/pineext
```

Make defconfig and start build

```
cd buildroot
make pinephone_defconfig
make
```

# Key generation

I've also implemented proof of concept on key creation and configuration management system.

![build_constellation](https://user-images.githubusercontent.com/125125677/226091553-b813d3d7-9042-4d17-a9c3-21536b7dd93b.png)

With this you can create required vault files and deploy them to MicroSD card with bootable OS image produced by buildroot. 

Please note that this implementation is work in progress state and not yet available here.