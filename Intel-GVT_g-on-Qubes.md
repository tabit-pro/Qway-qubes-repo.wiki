Intel GPU mediated pass-through technology allows to share GPU hardware between host and virtual machines. This experimental feature depends on modified Qubes OS core packages. The modification may increase vulnerability of the system, so use it with caution. Here is a short description how to setup the feature on Qubes OS with sources from repository.

## Requirements
Our 'proven to work' configuration is limited to Intel Kaby/Whiskey Lake and experimental Qubes r4.1, but [supported xengt platforms](https://01.org/node/28748) also work fine.

## Configure dom0
Build following packages and replace installed in Dom0:
* xen
* kernel
* libvirt
* xen-hvm-stubdom-linux

Add the following option to _GRUB_CMDLINE_LINUX_ in _/etc/default/grub_:
* _i915.enable_gvt=1_ - to enable GVT-g;

Sometimes it could be helpful to disable IOMMU to Intel Graphic Device (was default with Qubes 4.0): 
* _iommu=no-igfx_ parameter to _GRUB_CMDLINE_XEN_DEFAULT_;

Add _force_drivers+=" xengt "_ to _/etc/dracut.conf_ if xengt module wasn't loaded while booting gvt-enabled domU.

Don't forget to regenerate initrd image (_dracut -f_) and recreate grub menu (_grub2-mkconfig -o /boot/grub2/grub.cfg_).

## Modify domU template
Clone an existing fedora template and customize its configuration:
* build and install _xorg-dummy-egl_ or _xorg-modesetting-qbs_ package;
* replace _/etc/X11/xorg-qubes.conf.template_ with _xorg-qubes-egl.conf.template_ or _xorg-modesetting-qbs.conf.template_ to enable hardware accelerated driver;

## Create GPU VM
Create AppVM based on new template and make settings:
* switch VM mode to HVM;
* setup at least 1.5G memory;
* disable "Include in memory balancing" option;
* _qvm-prefs VMNAME kernelopts i915.modeset=1_;
* _qvm-features VMNAME video-model xengt_


## Known issues
Set maximum value at Total Graphic Memory in UEFI settings.

## Screenshots
![glmark](https://user-images.githubusercontent.com/49684805/71646212-6b0c7200-2cb2-11ea-92f0-a16b7e8c0694.png)
![mpv](https://user-images.githubusercontent.com/49684805/71646214-6e9ff900-2cb2-11ea-879b-56e384f96fdc.png)

## Based on
* [glamor acceleration which enables native OpenGL support](https://patchwork.freedesktop.org/patch/143119/)
* [GVT-g qemu implementation](https://github.com/intel/igvtg-qemu)
* [gvt-linux project](https://github.com/intel/gvt-linux)
* [xen.pg patches](https://github.com/xenserver/xen.pg.git)
