<a href="http://pentoo.ch"><img src="https://github.com/pentoo/pentoo-overlay/wiki/images/pentoo1.png"></a>

## Download

Please download copy of [The 'Beta ISO'](http://www.pentoo.ch/isos/Beta/) form the beta download folder.

gpg --keyserver hkps.pool.sks-keyservers.net --recv-keys A5DD1427DD11F94A

## Installation

**BIOS and UEFI Bootable USB :: Quick Install**

*Creating on GNU/Linux*

This method is recommended due to its simplicity. **This will irrevocably destroy all data on /dev/sdx**

Run the following command, replacing /dev/sdx with your drive, e.g. /dev/sdb. (do not append a partition number, so do not use something like /dev/sdb1)

```
dd bs=512k if=/path/to/pentoo-amd64-hardened-2015.0_RC*.iso of=/dev/sdx && sync
```
and wait patiently until the process is completed.

*Creating on Windows*

If you’re running under Windows, you’ll need to download the Win32 Disk Imager utility:

<a href="http://sourceforge.net/projects/win32diskimager/"><img src="https://a.fsdn.com/con/app/proj/win32diskimager/screenshots/Win32DiskImager-1.0.png"></a>

*Creating on OS X*

Run the following command, replacing /dev/diskx with your drive, e.g. /dev/disk7.

```
sudo dd if=/path/to/pentoo-amd64-hardened-2015.0_RC*.iso of=/dev/diskx bs=1m
```
and wait patiently until the process is completed.

## Set-up

**WARNING**: Very recently some changes were pushed to Pentoo which moved the Pentoo Overlay from /var/lib/layman to /var/db/repos.

#### Introduction
Pentoo Linux can be used as an overlay bringing a full set of tools and settings to an existing stable Gentoo setup.

#### Adding the overlay
##### Update the portage to the latest version
````
emerge --sync
````
##### Make sure that layman and subversion are installed
````
emerge app-portage/layman subversion 
````
##### Update list of overlays
````
layman -L
````
##### Add Pentoo overlay
````
layman -a pentoo
````
#### Add proper keywords/use flags and other settings. There are 3 options:

##### Option 1: Use one of Pentoo profiles
List all available profiles
````
eselect profile list
````
Select an appropriate Pentoo profile for your current setup
````
eselect profile set pentoo:pentoo/hardened/linux/amd64
````
##### Option 2: Use the "overlay" subprofile (gentoo profile + keywords/use files)
Remove an old profile
````
rm /etc/portage/make.profile
mkdir -p /etc/portage/make.profile
````
Create the /etc/portage/make.profile/parent file with the following context:
````
gentoo:hardened/linux/amd64                                                                                                     
gentoo:targets/desktop
pentoo:pentoo/overlay
````
switch to that profile
````
env-update && source /etc/profile 
````
##### Option 3: Manual
Create symlinks for necessary keywords/use files:
````
ln -s /var/lib/layman/pentoo/profiles/pentoo/base/package.accept_keywords/net-analyzer /etc/portage/package.keywords
ln -s /var/lib/layman/pentoo/profiles/pentoo/base/package.use/dev-ruby /etc/portage/package.use
````
Check changes and adjust other settings if required
See the next section for examples
````
emerge -DNupv world
````
##### Install the entire Pentoo 
````
emerge -DNu pentoo
````
or choose a separate package
````
emerge -DNu pentoo-wireless
````
##### Adjusting settings
To merge the overlay with your current setup smoother, additional changes can be made in a usual Gentoo way by modifying files in the /etc/portage directory. For example, you can disable additional wireless drivers by adding a file to the /etc/portage/package.use/ directory with the following content:
````
pentoo/pentoo -bluetooth
pentoo/pentoo-wireless -drivers
````
and disable unrequired global flags in the make.conf file:
````
USE="-bluetooth -gps -caps -livecd -ldap"
````
See the official Gentoo handbook for more details

## Update

To eliminate most of the question in IRC (#pentoo) and to start a good documentation process, here are the steps to bring your system up to date.

**WARNING**: The errors on your screen need to be read and acted upon, following these directions blindly will result in failure, then ridicule, then more failure.

### For the first time

##### Sync with the portage tree
````
emerge --sync
````
##### Modify /etc/portage/make.conf file for your system:

Please adjust your CFLAGS as desired, information can be found here: https://wiki.gentoo.org/wiki/CFLAGS
Do not modify these FLAGS unless you know what you are doing, always check the defaults first with: 
````
portageq envvar CFLAGS
````
This is the default for pentoo at the time of build:
````
# CFLAGS="-Os -mtune=nocona -pipe -ggdb"
````
A safe choice would be to keep whatever Pentoo defaults are, but optimize for your specific machine:
````
CFLAGS="${CFLAGS} -march=native"
CXXFLAGS="${CFLAGS}"
FCFLAGS="${CFLAGS}"
FFLAGS="${CFLAGS}"
````
MAKEOPTS is set automatically by the profile to jobs equal to processors, you do not need to set it.
````
ACCEPT_LICENSE="Oracle-BCLA-JavaSE NVIDIA-CUDA google-chrome Google-TOS PUEL baudline"
````
You may wish to edit your VIDEO_CARDS line to match your system better.
Example, for nvidia/ati users should add nvdia/fglrx flags:
````
VIDEO_CARDS="fbdev vga vesa nvidia"
````
Guest OS users should add virtualbox/vmware or qxl flag(s):
````
VIDEO_CARDS="fbdev vga vesa virtualbox"
````
##### Modify your profile only if you know what you are doing, default should be fine for most users
````
eselect profile list
eselect profile set <number>
````
*Follow the pentoo-updater below*
### On regular basis
Pay extra attention on upgrading kernel, gcc, python or any other system package. It is important to upgrade these packages properly before moving to the next step. You might also need to understand Upgrading Gentoo generic guideline.

Very recently some changes were pushed to Pentoo which moved the Pentoo Overlay from /var/lib/layman to /var/db/repos so:

##### If you have /var/db/repos/pentoo:

````
cd /var/db/repos/pentoo
git pull
./scripts/pentoo-updater.sh
````

everything should work now,


##### If you have /var/lib/layman/pentoo:

````
cd /var/lib/layman/pentoo
git pull
./scripts/pentoo-updater.sh
````

everything should work now,


##### This syncs the gentoo and pentoo repos like "apt-get update" in debian
````
emerge --sync
````
##### This updates all the normal packages like "apt-get upgrade" in debian
````
emerge --deep --update --newuse world -vt
````
##### This optionally merges in changed config files. unchanged files are merged automatically
````
etc-update
````
##### This removes old packages which are not needed like "apt-get autoremove" in debian
````
emerge --depclean
````
##### This rebuilds anything which may have been broken in update
````
emerge @preserved-rebuild
````
##### This checks all the programs installed from VCS for new revisions and updates if needed
````
smart-live-rebuild
````
##### Verifies there is no breakage after updates
````
revdep-rebuild
````
##### merge in any new config files
````
etc-update
````
##### clean up the distfiles/packages dirs to remove old/un-needed files
````
eclean-dist -d && eclean-pkg -d
````
*Check /var/log/portage/elog/summary.log file*

##### Kernel update
Follow the usual Gentoo way. Once the source is installed, download the latest config and run:
````
genkernel --no-clean --luks --gpg all
````

##### You might need to run extra commands. For example:
````
emerge @x11-module-rebuild
eselect java-vm set system icedtea-bin-7
````
*Run the following command under each regular user's account*
##### Regenerate the main menu for XFCE WM (or "-e" for e17, "-k" for KDE)
````
genmenu.py -x
````
after python/perl upgrade:
````
perl-cleaner --modules
python-updater
````

Discussion and support available on irc.freenode.net  **#pentoo**

## Remove

Uninstall whatever was installed
````
emerge -C pentoo
````
or a separate package
````
emerge -C pentoo-wireless
````
If you installed multiple individual packages, use the following command to get the list:
````
cd /var/db/pkg ; for x in */* ; do [[ `cat ${x}/repository` == "pentoo" ]] && echo "${x}"; done
````
Clean up the system and remove the overlay from your repository:
````
emerge --depclean
eclean-dist
revdep-rebuild
layman -d pentoo
````
