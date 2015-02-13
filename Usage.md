This page assumes that you have your development environment setup. If you do not, please see the following for instructions:

https://github.com/rianquinn/qemu-1.4/wiki/Setup

Once you have OpenXT and the QEMU development environment setup, you should be ready to start making changes to QEMU. The last step in the setup instructions has you download the qemu-1.4 repo. This repo contains the current version of QEMU 1.4 that we are using, as well as all of the patches that we are currently applying to this repo. This repo also contains a script called:

    update-meta-layer.sh

This script will take a diff of your changes, generate a patch, and upload this patch to your OpenXT build. All you have to do is provide it with the location of your build, and a rev #. For example, on my system I would run:

    ./update-meta-layer.sh ~/openxt/builds/qemu14/ 10

There are two ways to use this script. The first is to leave the rev # the same. To do this, you would do the following (T1 and T2 stand for terminal 1 and terminal 2, assuming that T1 is your qemu-1.4 dir, and T2 is the build folder for your OpenXT build):

    T1: ./update-meta-layer.sh ~/openxt/builds/qemu14/ 10
    T2: MACHINE=xenclient-dom0 ./bb -c cleanall qemu-dm
    T2: MACHINE=xenclient-dom0 ./bb qemu-dm

This will rebuild all of qemu-dm. If you are working in a stubdomain, you need to do the following:

    T1: ./update-meta-layer.sh ~/openxt/builds/qemu14/ 10
    T2: MACHINE=xenclient-stubdomain ./bb -c cleanall qemu-dm-stubdom
    T2: MACHINE=xenclient-stubdomain ./bb qemu-dm-stubdom

The other way to use this script, is to increase the rev, each time you make a change to QEMU. This will cause openembedded to detect your change, and rebuild. 

    T1: ./update-meta-layer.sh ~/openxt/builds/qemu14/ 10
    T2: MACHINE=xenclient-dom0 ./bb qemu-dm

    T1: ./update-meta-layer.sh ~/openxt/builds/qemu14/ 11
    T2: MACHINE=xenclient-dom0 ./bb qemu-dm

If you plan to test these changes you will need to rebuild the images themselves, and then rerun the "ship" command in order to create the final iso/netboot for testing.  

    T2: MACHINE=xenclient-dom0 ./bb -c cleanall xenclient-dom-initramfs-image
    T2: MACHINE=xenclient-dom0 ./bb xenclient-dom-initramfs-image
    cd ..
    ./do_build -s ship

Once you have completed a bug, you should have a set of changed in the QEMU code. Commit these changes to git, and then you can run to create a patch file that can be submitted for review. 

    git format-patch

### Notes:

The update script uses "git diff" to generate the patch that is provided to the meta layer. If you commit your changed, git diff will no longer see your changes, in which case, you will need to:
* Generate a patch from the commit
* Manually add the patch to the meta layer
* Add the patch to the two template files so that they are loaded on the next use of the upload script
* Once complete, you will need to squash your commits into a single patch file for review