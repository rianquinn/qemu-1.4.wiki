    pushd build; 
    MACHINE=xenclient-stubdomain ./bb -c cleanall xenclient-stubdomain-initramfs-image qemu-dm-stubdom; 
    popd; 
    NEVER_GET_LOG=1 ./do_build.sh -s stubinitramfs; 
    scp ./build/tmp-eglibc/deploy/images/xenclient-stubdomain-initramfs-image-xenclient-stubdomain.cpio.gz root@<ip address>:/usr/lib/xen/boot/stubdomain-initramfs
