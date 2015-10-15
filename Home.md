## Welcome to the ebiso wiki!

Ebiso is a small program written in C, that creates UEFI bootable ISO image.

Its original intention was to help [ReaR](https://github.com/rear/rear) create UEFI bootable ISO on SLES11, where its standard tools lacks this option.

Testing was done so far on **SLES11** (with BL460 Gen9/VirtualBox/KVM) and **Centos** (VirtualBox/KVM). If you've tested ebiso on other OSes or hardware please let me know the results.
 
I'm still working on new features for ebiso so please be patient. Currently there are only few features but I hope that over the time it will be closer and closer to standards like ISO9660, RRIP or maybe Joliet.