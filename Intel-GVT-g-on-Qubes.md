Intel GPU mediated pass-through technology allows to share GPU hardware between host and virtual machines. This experimental feature requires of modifying Qubes OS core packages. This modification can increase stability and vulnerability Qubes OS, so use with caution. This is short description how to setup feature on Qubes OS with sources from this repository.

## Requirements
Only Qubes version 4.1 is supported mostly because of Xen hypervisor. While there are no official release or pre-releases this version, it is [available](https://openqa.qubes-os.org/tests/7627/asset/iso/Qubes-4.1-20200416-x86_64.iso) from automated testing infrastructure.  

## Build packages
Clone repository and build this packages:
* xen
* kernel
* libvirt
* xen-hvm-stubdom-linux

## Configure dom0

Add the following options to _GRUB_CMDLINE_LINUX_ in _/etc/default/grub_:
* _i915.enable_gvt=1_ - to enable GVT-g;
* _intel_iommu=igfx_off_ - to avoid domU stability issues.

Add _force_drivers+="xengt"_ to _/etc/dracut.conf_ if xengt module wasn't loaded while booting gvt-enabled domU.

Don't forget to regenerate initrd image (_dracut -f_) and recreate grub menu (_grub2-mkconfig -o /boot/grub2/grub.cfg_).

## Modify domU template
It needs to modify VM environment to use GPU. Simple way is to clone existing fedora template and customize the configuration:
* install _xorg-dummy-egl_ package;
* replace _/etc/X11/xorg-qubes.conf.template_ with _xorg-qubes-egl.conf.template_ to enable hardware accelerated dummy driver.

## Create GPU VM
Create AppVM based on new template and make this settings:
* switch VM mode to HVM;
* setup at least 1.5G memory;
* disable "Include in memory balancing" option;
* _qvm-prefs VMNAME kernelopts i915.modeset=1_;
* _qvm-features VMNAME video-model xengt_