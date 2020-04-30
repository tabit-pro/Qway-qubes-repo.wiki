Intel GPU mediated pass-through technology allows to share GPU hardware between host and virtual machines. This experimental feature requires of modifying Qubes OS core packages. This modification may increase vulnerability Qubes OS, so use with caution. Here is short description how to setup feature on Qubes OS with sources from repository.

## Requirements
Our 'proven to work' configuration is limited to Intel KabyLake and experimental Qubes r4.1, but [supported xengt platforms](https://01.org/node/28748) also work fine.

## Configure dom0
Build following packages and replace installed in Dom0:
* xen
* kernel
* libvirt
* xen-hvm-stubdom-linux

Add the following options to _GRUB_CMDLINE_LINUX_ in _/etc/default/grub_:
* _i915.enable_gvt=1_ - to enable GVT-g;
* _intel_iommu=igfx_off_ - to avoid domU stability issues.

Add _force_drivers+="xengt"_ to _/etc/dracut.conf_ if xengt module wasn't loaded while booting gvt-enabled domU.

Don't forget to regenerate initrd image (_dracut -f_) and recreate grub menu (_grub2-mkconfig -o /boot/grub2/grub.cfg_).

## Modify domU template
It needs to modify VM environment to use GPU. Simple way is to clone existing fedora template and customize the configuration:
* build and install _xorg-dummy-egl_ package;
* replace _/etc/X11/xorg-qubes.conf.template_ with _xorg-qubes-egl.conf.template_ to enable hardware accelerated dummy driver;
* add GDK_RENDERING="image" in /etc/environment (gtk rendering issue);
* add 'session	required pam_env.so' string to /etc/pam.d/qubes-gui-agent to enable environment variables setting.

## Create GPU VM
Create AppVM based on new template and make settings:
* switch VM mode to HVM;
* setup at least 1.5G memory;
* disable "Include in memory balancing" option;
* _qvm-prefs VMNAME kernelopts i915.modeset=1_;
* _qvm-features VMNAME video-model xengt_


## Known issues
There is an issue with a font rendering in gtk applications due to our basic EGL implementation. Turning off hardware acceleration on gtk side is a common workaround (set env variable _GDK_RENDERING=image_).

Maximize Total Graphic Memory in UEFI settings.

## Screenshots
![glmark](https://user-images.githubusercontent.com/49684805/71646212-6b0c7200-2cb2-11ea-92f0-a16b7e8c0694.png)
![mpv](https://user-images.githubusercontent.com/49684805/71646214-6e9ff900-2cb2-11ea-879b-56e384f96fdc.png)

## Based on
* [glamor acceleration which enables native OpenGL support](https://patchwork.freedesktop.org/patch/143119/)
* [GVT-g qemu implementation](https://github.com/intel/igvtg-qemu)
* [gvt-linux project](https://github.com/intel/gvt-linux)
* [xen.pg patches](https://github.com/xenserver/xen.pg.git)
