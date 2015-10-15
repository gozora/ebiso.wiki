### Usage:
    ebiso -e FILE -o FILE [-R] WORK_DIR
    ebiso -h
    ebiso -v

    Create UEFI bootable ISO image.

    Arguments:
        -e, --efi-boot=FILE                  Bootable image location.
                                             WARNING: Path must be relative to WORK_DIR!
        -o, --output=FILE                    Output file location. File will be overwritten, if exists.
        -R, --rock-ridge                     Use Rock Ridge Interchange Protocol (RRIP).
        -h, --help                           This screen.
        -v, --version                        Display version.

### Example:
    # ebiso -R -o /tmp/bootable.iso -e boot/centos.img /tmp/bootdirfiles