These instructions assume that you have a working OpenXT build environment. If you do not, see the following wiki page for instructions:

https://github.com/rianquinn/openxt-scripts/wiki/Instructions

Once you have a working environment, you will need to setup the QEMU meta layer. This layer is currently maintained by Brendan. To set it up, start by doing the following:

    cd build/repos
    git clone https://github.com/brendank310/meta-qemu-1.4-oxt.git

This will download the QEMU meta layer into your build. For bitbake to see the new meta layer, you will need to modify the bblayer.conf. To do this, do the following:

    cd ..
    vim conf/bblayers.conf

In this file add the following to the bottom of the list:

    ${TOPDIR}/repos/meta-qemu-1.4-oxt \

Finally, you will need to rebuild the system. To do this, you can run the following:

    cd ..
    ./do_build.sh -s initramfs,stubinitramfs,dom0,uivm,ndvm,syncvm,sysroot,installer,installer2,ship

You should now have OpenXT, with the new QEMU code. To setup the development environment, download the following repo. Note that I have been doing this in ~/openxt/sources/<tree name>/qemu-1.4 (assuming that you are using Chris's scripts for setting up OpenXT), however you can put this repo anywhere you want as the script will ask you for the location of your build. 

    git clone https://github.com/rianquinn/qemu-1.4.git