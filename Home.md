# Welcome to the pineext wiki!

This is small and experimental buildroot external tree to build simple firmware for Pinephone. 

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