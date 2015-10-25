* to use ebiso with ReaR add following option to **/etc/rear/local.conf** or **/etc/rear/site.conf**

`ISO_MKISOFS_BIN=<full_path_to_ebiso>/ebiso`

_WARNING: Your system must be set for UEFI boot, ebiso can't create legacy bootable ISOs yet._