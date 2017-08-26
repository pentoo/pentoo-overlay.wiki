<a href="http://pentoo.ch"><img src="https://github.com/pentoo/pentoo-overlay/wiki/images/pentoo1.png"></a>

#### Pentoo profiles and overlay
The Pentoo Linux features an overlay and profiles. "Overlays" are package trees for Portage. They contain additional ebuilds for Gentoo. Portage profiles specify default values for global and per-package USE flags and most variables of the /etc/portage/make.conf and define a set of system packages. Also it masks unstable package versions and USE flags. These techniques allow us to maintain capabilities of building a Linux-based operating system which inheriting all the Pentoo LiveCD goods and is a rolling release distribution which is essentially version-less once installed. Put simply, Pentoo is Gentoo with the pentoo overlay.
###### This overlay is available in layman so all you have to do is:
````
 layman -L 
 layman -a pentoo
````
Among other ebuilds we have a pentoo/pentoo meta ebuild too. A meta ebuild is an ebuild that doesn't install files by itself, but instead it's used to install a group of other ebuilds with one command. It accomplishes this by having all this other ebuilds as dependencies.

###### We have multiple pentoo profiles, which will install all the pentoo tools based on USE flags.
````
amd64           pentoo/default/linux/amd64                      stable
amd64           pentoo/default/linux/amd64/bleeding_edge        dev
amd64           pentoo/hardened/linux/amd64                     stable
amd64           pentoo/hardened/linux/amd64/binary              dev
amd64           pentoo/hardened/linux/amd64/bleeding_edge       dev

x86             pentoo/default/linux/x86                        stable
x86             pentoo/default/linux/x86/bleeding_edge          dev
x86             pentoo/hardened/linux/x86                       stable
x86             pentoo/hardened/linux/x86/binary                dev
x86             pentoo/hardened/linux/x86/bleeding_edge         dev

arm             pentoo/default/linux/arm/armv7a                 stable
arm             pentoo/default/linux/arm/armv7a/bleeding_edge   dev
arm             pentoo/hardened/linux/arm/armv7a                stable
arm             pentoo/hardened/linux/arm/armv7a/bleeding_edge  dev
arm             pentoo/default/linux/arm/armv6j                 stable
arm             pentoo/default/linux/arm/armv6j/bleeding_edge   dev
````