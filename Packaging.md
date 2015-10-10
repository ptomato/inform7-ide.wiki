On this page are the instructions for building a binary package of Gnome Inform 7 for your Linux distribution. 

You will do most of the work in a terminal, so open one before you begin. Any text in a shaded box is meant to be typed into the terminal window, unless otherwise indicated.

## Obtaining a copy of the source code (all platforms) ##

When packaging, do not work from the officially released source code archive. It does not include certain distribution-specific files necessary for packaging. Instead, check out a working copy of the source code, and get it ready for compiling, like this:

    git clone git://git.code.sf.net/p/gnome-inform7/code gnome-inform7
    cd gnome-inform7
    git checkout 6L02
    ./autogen.sh

Replace `6L02` by the version you are packaging. Bear in mind that the instructions on this page might not be valid for versions earlier than 6L02.

If you are making a package, _for your own use only_, from the latest development version, then omit the `git checkout 6L02` line. **Do not distribute packages made from the master branch on the Inform site or on GitHub!**

Remember to place the compiler binary (`ni`) in the `src/ni` subdirectory. (To get it, download the compiler package for Linux from the Inform website.) Ensure that it is the proper version. The version _must_ match the version declared in `configure.ac`.

You may want to test the program before packaging it; to do this, type

    ./configure
    make
    sudo make install

Inform 7 should appear among your applications, and you can open it. When you are satisfied that it works, type 

    sudo make uninstall

to remove it again, because you will also want to test the package you are building, and you don't want to confuse this version with the version in your package.

Now skip to the section below that pertains to your distribution.

## Regular old source code tarball ##

If you have previously configured to build an RPM or DEB package, first do

    ./configure --disable-rpm --disable-deb

Then

    make dist
    mv gnome-inform7-6L02.tar.gz Gnome_UI_Source_6L02.tar.gz

Renaming the file is because the Inform team prefers all the source code archives to have similar names.

To test the package, type

    tar xzf Gnome_UI_Source_6L02.tar.gz
    cp src/ni/ni gnome-inform7-6L02/src/ni
    cd gnome-inform7-6L02
    ./configure
    make
    sudo make install

Inform 7 should appear in your applications menu. When you are satisfied that it works, type

    sudo make uninstall

if you want to remove it again.

## Arch Linux ##

Install inform7 build dependency (if not already installed):

    wget https://aur.archlinux.org/packages/in/inform7/inform7.tar.gz
    tar xzf inform7.tar.gz
    (cd inform7; makepkg -i)

Build gnome-inform7 package:

    wget https://aur.archlinux.org/packages/gn/gnome-inform7/gnome-inform7.tar.gz
    tar xzf gnome-inform.tar.gz
    cd gnome-inform
    makepkg

If you are updating to a new version that is not yet available on the Arch User Repository (<http://aur.archlinux.org/>), you will need to edit the `PKGBUILD` file for inform7 and gnome-inform7:

1. Change pkgver to the new version
+ Run "makepkg -g" to generate new checksums, then copy the checksum output and replace the checksums in the PKGBUILD
+ Make any additional changes to the PKGBUILD if needed (e.g. adding patches)
+ Run "makepkg" to generate the package (run "makepkg --source" if you want to generate a source package)

## Fedora ##

Edit the `gnome-inform7.spec` file and change the version number and release number. The release number should consist of _&lt;release-version>_`.fc`_&lt;fedora-version>_, where _&lt;fedora-version>_ is the version of Fedora it was built from, and _&lt;release-version>_ is the sequential release number of this version of Inform on this platform. For example, if a second Fedora package was released of Inform 6E72, with corrected dependencies, then _&lt;release-version>_ would be `2`.

    ./configure --enable-rpm
    make rpm

To test the package for common mistakes, type

    rpmlint -i gnome-inform7-6L02-1.fc20.i686.rpm

As of 6F95, there should only be 1 error and 5 warnings about the package: (update this)

* statically-linked-binary /usr/libexec/gnome-inform7/ni
* no-version-in-last-changelog
* non-conffile-in-etc /etc/gconf/schemas/gnome-inform7.schemas
* no-manual-page-for-binary gnome-inform7
* dangerous-command-in-%pre rm
* dangerous-command-in-%post rm

If you feel like writing a manpage to eliminate the manpage warning, feel free. The other five are harmless and should be ignored. (The "dangerous command" originates from a GConf macro that is certainly harmless.) If other warnings appear, then you should consider fixing them before releasing the package.

You can also verify that everything works by installing the package and running Inform.

**TECHNICAL INFO**: This will first call `make dist` to create a clean source code archive, only with `gnome-inform7.spec` added to it. Then an RPM package is built using `rpmbuild`. It will generate a source RPM and a binary RPM. If the `redhat-rpm-config` package is installed, then it will also generate a debuginfo RPM.

## Ubuntu ##

First, _if you are packaging a new version,_ edit the `debian/changelog` file by giving the command `dch`, and put the version number of your release in it:

     gnome-inform7 (6L02-0ubuntu1) trusty; urgency=low
 
       * Updated to 6L02.
 
      -- Philip Chimento <philip.chimento@gmail.com>  Sun, 04 Jul 2010 11:04:07 -0400

The version number consists of the Inform version number, a dash, then the number of the Debian release this is based on (if none, then `0`), then `ubuntu`, then the Ubuntu sequential release number. Also replace `trusty` by the release name of your Ubuntu system, and my name and e-mail address by yours, and change the date.

If you are not packaging a new version, for example if you are packaging an already-released version for a different processor, then leave this file alone.

Then build the package:

    ./configure --enable-deb
    make deb

To test the package for common mistakes, type

    lintian -i gnome-inform7_6L02-0ubuntu1_i386.deb

This currently produces the following 1 error and 6 warnings:

* statically-linked-binary ./usr/lib/gnome-inform7/gnome-inform7/ni
* wrong-name-for-upstream-changelog usr/share/doc/gnome-inform7/ChangeLog.gz
* extra-license-file usr/share/doc/gnome-inform7/COPYING.gz
* extra-license-file usr/share/doc/gnome-inform7/frotz/COPYING.gz
* extra-license-file usr/share/doc/gnome-inform7/garglk/License.txt
* embedded-javascript-library usr/share/gnome-inform7/Extensions/Reserved/Templates/Parchment/jquery.min.js
* binary-without-manpage usr/bin/gnome-inform7

I am not sure how harmless some of these are. I will work on reducing their number, but for now, just ignore them. If new ones appear, consider fixing them.

**TECHNICAL INFO**: This will first call `make dist` to create a clean source code archive, unpack it, and copy the files from the `debian` directory into it. Then it will call `dpkg-buildpackage -rfakeroot -D -us -uc` to build the package.

## Debian ##

For Debian Wheezy (stable), proceed as for Ubuntu, with a slight change to how you should modify the `debian/changelog` file:

    gnome-inform7 (6L02-1) wheezy; urgency=low

      * Updated to 6L02.

     -- Philip Chimento <philip.chimento@gmail.com>  Tue, 06 Jul 2010 13:41:18 +0200

You will also have to edit the `debian/control` file so that the package has a build dependency on `gstreamer0.10-dev` instead of `gstreamer1.0-dev`, and `gstreamer0.10-tools` instead of `gstreamer-tools`.