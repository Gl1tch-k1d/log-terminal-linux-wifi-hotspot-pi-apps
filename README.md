OS: Debian GNU/Linux 13 (trixie)
OS architecture: 64-bit
Last updated Pi-Apps on: 05/28/2026
Latest Pi-Apps version: 05/30/2026
Kernel: aarch64 6.12.75+rpt-rpi-v8
Device model: Raspberry Pi 5 Model B Rev 1.1
SOC identifier: bcm2712
Machine-id (hashed): 44b029371e23591b6122a680f608560e80b584eb
Serial-number (hashed): 3b8603307631311e2b0c52f3e00b12948c943a27
Cpu name: Cortex-A76
Ram size: 15.99 GB
Raspberry Pi OS image version: 2026-04-13
Language: en_US.UTF-8

BEGINNING OF LOG FILE:
-----------------------

Will install these packages: bash util-linux procps hostapd iproute2 iw haveged dnsmasq | network-manager iptables make gcc g++ build-essential pkg-config libgtk-3-0 libgtk-3-dev libqrencode-dev libpng-dev 
Creating an empty apt-package to install the necessary apt packages...
It will be named: pi-apps-e1d28bf5
Depends: bash, build-essential, dnsmasq | network-manager, g++, gcc, haveged, hostapd, iproute2, iptables, iw, libgtk-3-0, libgtk-3-dev, libpng-dev, libqrencode-dev, make, pkg-config, procps, util-linux
Running sudo apt update...
Hit:1 http://deb.debian.org/debian-security trixie-security InRelease
Hit:2 http://deb.debian.org/debian trixie InRelease
Hit:3 http://deb.debian.org/debian trixie-updates InRelease
Hit:4 https://Pi-Apps-Coders.github.io/box64-debs/debian ./ InRelease
Hit:5 https://Pi-Apps-Coders.github.io/box86-debs/debian ./ InRelease
apt update complete.
Installing the pi-apps-e1d28bf5 package...
Solving dependencies...
Some packages could not be installed. This may mean that you have
requested an impossible situation or if you are using the unstable
distribution that some required packages have not yet been created
or been moved out of Incoming.
The following information may help to resolve the situation:
The following packages have unmet dependencies:
 pi-apps-e1d28bf5 : Depends: libgtk-3-dev but it is not installable
E: Unable to correct problems, you have held broken packages.
E: The following information from --solver 3.0 may provide additional context:
   Unable to satisfy dependencies. Reached two conflicting decisions:
   1. pi-apps-e1d28bf5:arm64=1.0 is selected for install
   2. pi-apps-e1d28bf5:arm64 Depends libgtk-3-dev
      but none of the choices are installable:
      - libgtk-3-dev:arm64 Depends gir1.2-gtk-3.0 (= 3.24.49-3)
        but none of the choices are installable:
        - gir1.2-gtk-3.0:arm64=3.24.49-3 is not selected for install
Apt finished.
Failed to install the packages!
The APT reported these errors:
E: Unable to correct problems, you have held broken packages.
E: The following information from --solver 3.0 may provide additional context:

Failed to install Linux Wifi Hotspot!
◢◣Need help? Copy the ENTIRE terminal output or take a screenshot.
Please ask on Github: https://github.com/Botspot/pi-apps/issues/new/choose
Or on Discord: https://discord.gg/RXSTvaUvuu
Additional log diagnosis for developers below:

Package: libgtk-3-dev
Source: gtk+3.0
Version: 3.24.49-3
Installed-Size: 14088
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gir1.2-gdk-3.0-dev (= 3.24.49-3), gir1.2-gdkx11-3.0-dev (= 3.24.49-3), gir1.2-gtk-3.0-dev (= 3.24.49-3)
Depends: gir1.2-gtk-3.0 (= 3.24.49-3), libatk-bridge2.0-dev (>= 2.15.1), libatk1.0-dev (>= 2.35.1), libcairo2-dev (>= 1.14.0), libegl1-mesa-dev, libepoxy-dev (>= 1.0), libfontconfig-dev, libfribidi-dev (>= 0.19.7), libgdk-pixbuf-2.0-dev (>= 2.40.0), libglib2.0-dev (>= 2.57.2), libpango1.0-dev (>= 1.44.0), libwayland-dev (>= 1.23), libx11-dev, libxcomposite-dev, libxcursor-dev, libxdamage-dev, libxext-dev, libxfixes-dev, libxi-dev, libxinerama-dev, libxkbcommon-dev, libxrandr-dev, pkgconf, wayland-protocols (>= 1.41), gir1.2-atk-1.0-dev, gir1.2-cairo-1.0-dev, gir1.2-gdkpixbuf-2.0-dev, gir1.2-gio-2.0-dev, gir1.2-pango-1.0-dev, gir1.2-xlib-2.0-dev, libcloudproviders-dev (>= 0.3.2), libgtk-3-common (>= 3.24.49-3), libgtk-3-0t64 (= 3.24.49-3)
Suggests: libgtk-3-doc
Description-en: development files for the GTK library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the header and development files which are
 needed for building GTK applications.
Description-md5: 4fe57949589093654313cc79d6da8008
Multi-Arch: same
Homepage: https://www.gtk.org/
Tag: devel::lang:c, devel::library, implemented-in::c, interface::graphical,
 interface::x11, role::devel-lib, role::program, uitoolkit::gtk
Section: libdevel
Priority: optional
Filename: pool/main/g/gtk+3.0/libgtk-3-dev_3.24.49-3_arm64.deb
Size: 1129496
MD5sum: f4b7eb90a3d3b2735c73ca7eeeb5d7a6
SHA256: 83ee43ba00793fe87840e195097b00d087dad9a550f453ca53a36816f6a636aa

libgtk-3-dev:
  Installed: (none)
  Candidate: 3.24.49-3
  Version table:
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
Listing...
libgtk-3-dev/stable 3.24.49-3 arm64

libgtk-3-dev/stable 3.24.49-3 armhf

NOTE: This is only a simulation!
      apt-get needs root privileges for real execution.
      Keep also in mind that locking is deactivated,
      so don't depend on the relevance to the real current situation!
Reading package lists...
Building dependency tree...
Reading state information...
Solving dependencies...
Some packages could not be installed. This may mean that you have
requested an impossible situation or if you are using the unstable
distribution that some required packages have not yet been created
or been moved out of Incoming.
The following information may help to resolve the situation:

The following packages have unmet dependencies:
 libgtk-3-dev : Depends: gir1.2-gtk-3.0 (= 3.24.49-3) but it is not going to be installed
                Depends: libcairo2-dev (>= 1.14.0) but it is not going to be installed
                Depends: libpango1.0-dev (>= 1.44.0) but it is not going to be installed
                Depends: libwayland-dev (>= 1.23) but it is not going to be installed
                Depends: gir1.2-pango-1.0-dev
                Depends: libgtk-3-common (>= 3.24.49-3) but it is not going to be installed
                Depends: libgtk-3-0t64 (= 3.24.49-3) but it is not going to be installed
E: Unable to correct problems, you have held broken packages.
E: The following information from --solver 3.0 may provide additional context:
   Unable to satisfy dependencies. Reached two conflicting decisions:
   1. libgtk-3-dev:arm64 Depends gir1.2-gtk-3.0 (= 3.24.49-3)
      but none of the choices are installable:
      - gir1.2-gtk-3.0:arm64=3.24.49-3 is not selected for install
   2. libgtk-3-dev:arm64=3.24.49-3 is selected for install
Package: libcairo2-dev
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 235
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: libcairo-dev
Depends: libcairo-gobject2 (= 1.18.4-1+b1), libcairo-script-interpreter2 (= 1.18.4-1+b1), libcairo2 (= 1.18.4-1+b1), libfontconfig-dev, libfreetype-dev (>= 2.13), libglib2.0-dev, libpixman-1-dev, libpng-dev, libsm-dev, libx11-dev, libxcb-render0-dev, libxcb-shm0-dev, libxcb1-dev, libxext-dev, libxrender-dev
Suggests: libcairo2-doc
Description-en: Development files for the Cairo 2D graphics library
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the development libraries, header files needed by
 programs that want to compile with Cairo.
Description-md5: 07fe86d11452aa2efc887db335b46f58
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: devel::library, role::devel-lib, uitoolkit::gtk
Section: libdevel
Priority: optional
Filename: pool/main/c/cairo/libcairo2-dev_1.18.4-1+b1_arm64.deb
Size: 43392
MD5sum: 1b186c2b0af5b40aa7210029a42ac7b4
SHA256: d20b8c6a96d9c8df192c6c44218466951c5d95f9587af845c699582c94fd79a2

Package: libgtk-3-0t64
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 11248
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: gtk+3.0
Version: 1:3.24.49-3+rpt8
Replaces: libgtk-3-0 (<< 1:3.24.41-1.1)
Provides: gtk3-binver-3.0.0, libgtk-3-0 (= 1:3.24.49-3+rpt8)
Depends: adwaita-icon-theme, hicolor-icon-theme, shared-mime-info, libatk-bridge2.0-0t64 (>= 2.15.1), libatk1.0-0t64 (>= 2.35.1), libc6 (>= 2.38), libcairo-gobject2 (>= 1.14.0), libcairo2 (>= 1.14.0), libcloudproviders0 (>= 0.3.2), libcolord2 (>= 0.1.10), libcups2t64 (>= 1.7.0), libepoxy0 (>= 1.4.3), libfontconfig1 (>= 2.12.6), libfribidi0 (>= 0.19.7), libgdk-pixbuf-2.0-0 (>= 2.40.0), libglib2.0-0t64 (>= 2.78.0), libharfbuzz0b (>= 2.2.0), libpango-1.0-0 (>= 1.45.5), libpangocairo-1.0-0 (>= 1.44.0), libpangoft2-1.0-0 (>= 1.44.0), libwayland-client0 (>= 1.23), libwayland-cursor0 (>= 1.23), libwayland-egl1 (>= 1.23), libx11-6 (>= 2:1.4.99.1), libxcomposite1 (>= 1:0.4.6), libxcursor1 (>> 1.1.2), libxdamage1 (>= 1:1.1), libxext6, libxfixes3, libxi6 (>= 2:1.2.99.4), libxinerama1 (>= 2:1.1.4), libxkbcommon0 (>= 0.5.0), libxrandr2 (>= 2:1.5.0), libgtk-3-common (>= 1:3.24.49-3+rpt8)
Recommends: libgtk-3-bin, librsvg2-common
Suggests: gvfs
Breaks: libgtk-3-0 (<< 1:3.24.41-1.1), libgtk-layer-shell0 (<< 0.9.0)
Description: GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the shared libraries.
Description-md5: 
Homepage: https://www.gtk.org/

Package: libgtk-3-0t64
Source: gtk+3.0
Version: 3.24.49-3
Installed-Size: 11248
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libgtk-3-0 (<< 3.24.41-1.1)
Provides: gtk3-binver-3.0.0, libgtk-3-0 (= 3.24.49-3)
Depends: adwaita-icon-theme, hicolor-icon-theme, shared-mime-info, libatk-bridge2.0-0t64 (>= 2.15.1), libatk1.0-0t64 (>= 2.35.1), libc6 (>= 2.38), libcairo-gobject2 (>= 1.14.0), libcairo2 (>= 1.14.0), libcloudproviders0 (>= 0.3.2), libcolord2 (>= 0.1.10), libcups2t64 (>= 1.7.0), libepoxy0 (>= 1.4.3), libfontconfig1 (>= 2.12.6), libfribidi0 (>= 0.19.7), libgdk-pixbuf-2.0-0 (>= 2.40.0), libglib2.0-0t64 (>= 2.78.0), libharfbuzz0b (>= 2.2.0), libpango-1.0-0 (>= 1.45.5), libpangocairo-1.0-0 (>= 1.44.0), libpangoft2-1.0-0 (>= 1.44.0), libwayland-client0 (>= 1.23), libwayland-cursor0 (>= 1.23), libwayland-egl1 (>= 1.23), libx11-6 (>= 2:1.4.99.1), libxcomposite1 (>= 1:0.4.6), libxcursor1 (>> 1.1.2), libxdamage1 (>= 1:1.1), libxext6, libxfixes3, libxi6 (>= 2:1.2.99.4), libxinerama1 (>= 2:1.1.4), libxkbcommon0 (>= 0.5.0), libxrandr2 (>= 2:1.5.0), libgtk-3-common (>= 3.24.49-3)
Recommends: libgtk-3-bin, librsvg2-common
Suggests: gvfs
Breaks: libgtk-3-0 (<< 3.24.41-1.1), libgtk-layer-shell0 (<< 0.9.0)
Description-en: GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the shared libraries.
Description-md5: 02e4be37fe9843eb98242e33800e4fb6
Multi-Arch: same
Homepage: https://www.gtk.org/
Section: libs
Priority: optional
Filename: pool/main/g/gtk+3.0/libgtk-3-0t64_3.24.49-3_arm64.deb
Size: 2564512
MD5sum: 49b7252df1e00628a3d1e09cc1673fda
SHA256: 84f5dfbeadf9fc8c1e12f18a2010b1cce45481aba5c3db427d98d6601d95ec82

Package: libgtk-3-common
Status: install ok installed
Priority: optional
Section: misc
Installed-Size: 30916
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Multi-Arch: foreign
Source: gtk+3.0
Version: 1:3.24.49-3+rpt8
Replaces: libgtk-3-dev (<< 1:3.24.30-3~)
Depends: dconf-gsettings-backend | gsettings-backend
Recommends: libgtk-3-0t64
Breaks: libgtk-3-dev (<< 1:3.24.30-3~)
Conffiles:
 /etc/gtk-3.0/im-multipress.conf c358838e1789c1d4e6da7f525fc922cf
Description: common files for the GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the common files which the libraries need.
Description-md5: 
Homepage: https://www.gtk.org/

Package: libgtk-3-common
Source: gtk+3.0
Version: 3.24.49-3
Installed-Size: 30916
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Replaces: libgtk-3-dev (<< 3.24.30-3~)
Depends: dconf-gsettings-backend | gsettings-backend
Recommends: libgtk-3-0t64
Breaks: libgtk-3-dev (<< 3.24.30-3~)
Description-en: common files for the GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the common files which the libraries need.
Description-md5: 80ace64c76aad30366eb036871cfaf48
Multi-Arch: foreign
Homepage: https://www.gtk.org/
Tag: role::app-data, uitoolkit::gtk, x11::theme
Section: misc
Priority: optional
Filename: pool/main/g/gtk+3.0/libgtk-3-common_3.24.49-3_all.deb
Size: 4908188
MD5sum: d137148698999b9be3864e1301ee9e0c
SHA256: 9161bd6b9933384073ac5bacd6a3bb1e2998877a605411d73041fb0b7fadd605

Package: libpango1.0-dev
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 1614
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gir1.2-pango-1.0-dev (= 1.56.3-1), gir1.2-pangocairo-1.0-dev (= 1.56.3-1), gir1.2-pangofc-1.0-dev (= 1.56.3-1), gir1.2-pangoft2-1.0-dev (= 1.56.3-1), gir1.2-pangoot-1.0-dev (= 1.56.3-1), gir1.2-pangoxft-1.0-dev (= 1.56.3-1)
Depends: gir1.2-pango-1.0 (= 1.56.3-1), libcairo2-dev (>= 1.18.0), libfontconfig-dev (>= 2.15.0), libfreetype-dev, libfribidi-dev, libglib2.0-dev (>= 2.80), libharfbuzz-dev (>= 8.4.0), libpango-1.0-0 (= 1.56.3-1), libpangocairo-1.0-0 (= 1.56.3-1), libpangoft2-1.0-0 (= 1.56.3-1), libpangoxft-1.0-0 (= 1.56.3-1), libsysprof-capture-4-dev (>= 3.38.0), libthai-dev, libx11-dev, libxft-dev, libxrender-dev, pango1.0-tools (= 1.56.3-1), pkgconf
Suggests: libpango1.0-doc
Description-en: Development files for the Pango
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the header files and some files needed for development
 with Pango.
Description-md5: 0f883ef601a4a2795f29e08f094ec275
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/p/pango1.0/libpango1.0-dev_1.56.3-1_arm64.deb
Size: 155512
MD5sum: f0c208430e4443aee3d9079d06707fb5
SHA256: 0d0aaeda95bfe691cb3d456361e83a112eb764f165957e752f5f2358d931ff48

Package: libwayland-dev
Source: wayland
Version: 1.23.1-3
Installed-Size: 620
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libwayland-client0 (= 1.23.1-3), libwayland-server0 (= 1.23.1-3), libwayland-cursor0 (= 1.23.1-3), libwayland-egl1 (= 1.23.1-3), libwayland-bin (= 1.23.1-3), libffi-dev
Suggests: libwayland-doc
Description-en: wayland compositor infrastructure - development files
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package contains the development headers for the Wayland libraries.
 Non-developers likely have little use for this package.
Description-md5: b6a54f87f98181416660d9c2f8532325
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/w/wayland/libwayland-dev_1.23.1-3_arm64.deb
Size: 73896
MD5sum: 60350d332e47fb887503a8f23742d78f
SHA256: 0f93e9f114479730d172c244289b983959159d22c1eeb954bead49a4e6072af2

gir1.2-pango-1.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libcairo2-dev:
  Installed: (none)
  Candidate: 1.18.4-1+b1
  Version table:
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgtk-3-0t64:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgtk-3-common:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
libpango1.0-dev:
  Installed: (none)
  Candidate: 1.56.3-1
  Version table:
     1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-dev:
  Installed: (none)
  Candidate: 1.23.1-3
  Version table:
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
Listing...
libcairo2-dev/stable 1.18.4-1+b1 arm64

libcairo2-dev/stable 1.18.4-1+b1 armhf

libgtk-3-0t64/now 1:3.24.49-3+rpt8 arm64 [installed,local]
libgtk-3-0t64/stable 3.24.49-3 arm64

libgtk-3-0t64/now 1:3.24.49-3+rpt8 armhf [installed,local]
libgtk-3-0t64/stable 3.24.49-3 armhf

libgtk-3-common/now 1:3.24.49-3+rpt8 all [installed,local]
libgtk-3-common/stable,stable 3.24.49-3 all

libpango1.0-dev/stable 1.56.3-1 arm64

libpango1.0-dev/stable 1.56.3-1 armhf

libwayland-dev/stable 1.23.1-3 arm64

libwayland-dev/stable 1.23.1-3 armhf

NOTE: This is only a simulation!
      apt-get needs root privileges for real execution.
      Keep also in mind that locking is deactivated,
      so don't depend on the relevance to the real current situation!
Reading package lists...
Building dependency tree...
Reading state information...
libgtk-3-0t64 is already the newest version (1:3.24.49-3+rpt8).
libgtk-3-0t64 set to manually installed.
libgtk-3-common is already the newest version (1:3.24.49-3+rpt8).
libgtk-3-common set to manually installed.
Solving dependencies...
Some packages could not be installed. This may mean that you have
requested an impossible situation or if you are using the unstable
distribution that some required packages have not yet been created
or been moved out of Incoming.
The following information may help to resolve the situation:

The following packages have unmet dependencies:
 libcairo2-dev : Depends: libcairo-gobject2 (= 1.18.4-1+b1) but 1.18.4-1+rpt1 is to be installed
                 Depends: libcairo-script-interpreter2 (= 1.18.4-1+b1) but 1.18.4-1+rpt1 is to be installed
                 Depends: libcairo2 (= 1.18.4-1+b1) but 1.18.4-1+rpt1 is to be installed
                 Depends: libpixman-1-dev but it is not going to be installed
 libwayland-dev : Depends: libwayland-client0 (= 1.23.1-3) but 1.24.0-2~bpo13+1~rpt1 is to be installed
                  Depends: libwayland-server0 (= 1.23.1-3) but 1.24.0-2~bpo13+1~rpt1 is to be installed
                  Depends: libwayland-cursor0 (= 1.23.1-3) but 1.24.0-2~bpo13+1~rpt1 is to be installed
                  Depends: libwayland-egl1 (= 1.23.1-3) but 1.24.0-2~bpo13+1~rpt1 is to be installed
E: Unable to correct problems, you have held broken packages.
E: The following information from --solver 3.0 may provide additional context:
   Unable to satisfy dependencies. Reached two conflicting decisions:
   1. libwayland-dev:arm64 Depends libwayland-cursor0 (= 1.23.1-3)
      but none of the choices are installable:
      - libwayland-cursor0:arm64=1.23.1-3 is not selected for install
   2. libwayland-dev:arm64=1.23.1-3 is selected for install
Package: bash
Source: bash (5.2.37-2)
Version: 5.2.37-2+b9
Essential: yes
Installed-Size: 7359
Maintainer: Matthias Klose <doko@debian.org>
Architecture: arm64
Depends: base-files (>= 2.1.12), debianutils (>= 5.6-0.1)
Pre-Depends: libc6 (>= 2.38), libtinfo6 (>= 6)
Recommends: bash-completion
Suggests: bash-doc
Description-en: GNU Bourne Again SHell
 Bash is an sh-compatible command language interpreter that executes
 commands read from the standard input or from a file.  Bash also
 incorporates useful features from the Korn and C shells (ksh and csh).
 .
 Bash is ultimately intended to be a conformant implementation of the
 IEEE POSIX Shell and Tools specification (IEEE Working Group 1003.2).
 .
 The Programmable Completion Code, by Ian Macdonald, is now found in
 the bash-completion package.
Description-md5: 3522aa7b4374048d6450e348a5bb45d9
Multi-Arch: foreign
Homepage: http://tiswww.case.edu/php/chet/bash/bashtop.html
Tag: admin::TODO, devel::TODO, devel::interpreter, implemented-in::c,
 interface::shell, interface::text-mode, role::program,
 scope::application, suite::gnu, uitoolkit::ncurses
Section: shells
Priority: required
Filename: pool/main/b/bash/bash_5.2.37-2+b9_arm64.deb
Size: 1456660
MD5sum: 9da5bf6fd5608a17ccedd97794837be8
SHA256: f9b0e4eb4ae81b3934a3211d755de26fa03881af3f159eb582437d3e8f55d9eb

Package: build-essential
Version: 12.12
Installed-Size: 17
Maintainer: Matthias Klose <doko@debian.org>
Architecture: arm64
Depends: libc6-dev | libc-dev, gcc (>= 4:14.2), g++ (>= 4:14.2), make, dpkg-dev (>= 1.22.11)
Description-en: Informational list of build-essential packages
 If you do not plan to build Debian packages, you don't need this
 package.  Starting with dpkg (>= 1.14.18) this package is required
 for building Debian packages.
 .
 This package contains an informational list of packages which are
 considered essential for building Debian packages.  This package also
 depends on the packages on that list, to make it easy to have the
 build-essential packages installed.
 .
 If you have this package installed, you only need to install whatever
 a package specifies as its build-time dependencies to build the
 package.  Conversely, if you are determining what your package needs
 to build-depend on, you can always leave out the packages this
 package depends on.
 .
 This package is NOT the definition of what packages are
 build-essential; the real definition is in the Debian Policy Manual.
 This package contains merely an informational list, which is all
 most people need.   However, if this package and the manual disagree,
 the manual is correct.
Description-md5: 90ef0ef86cafda0bd16f746eb621d9da
Build-Essential: yes
Tag: devel::packaging, interface::commandline, role::data, role::program,
 scope::utility, suite::debian
Section: devel
Priority: optional
Filename: pool/main/b/build-essential/build-essential_12.12_arm64.deb
Size: 4624
MD5sum: f05c25ec88e6299cf2aca6ff1e1fb6f1
SHA256: 3278c93c699f9c12b6f7fe8e03393aa50d1c6b1c4b35da8f15b1c7bae67dc961

Package: dnsmasq
Version: 2.91-1+deb13u1
Installed-Size: 155
Maintainer: Simon Kelley <simon@thekelleys.org.uk>
Architecture: all
Depends: netbase, dnsmasq-base, runit-helper (>= 2.14.0~)
Suggests: resolvconf
Conflicts: resolvconf (<< 1.15), runit (<< 2.1.2-51~)
Breaks: runit (<< 2.1.2-51~)
Description-en: Small caching DNS proxy and DHCP/TFTP server - system daemon
 Dnsmasq is a lightweight, easy to configure, DNS forwarder and DHCP
 server. It is designed to provide DNS and optionally, DHCP, to a
 small network. It can serve the names of local machines which are
 not in the global DNS. The DHCP server integrates with the DNS
 server and allows machines with DHCP-allocated addresses
 to appear in the DNS with names configured either in each host or
 in a central configuration file. Dnsmasq supports static and dynamic
 DHCP leases and BOOTP/TFTP for network booting of diskless machines.
Description-md5: 7b36911676b04203658c6857a166934f
Homepage: https://www.thekelleys.org.uk/dnsmasq/doc.html
Multi-Arch: foreign
Pre-Depends: init-system-helpers (>= 1.54~)
Section: net
Priority: optional
Filename: pool/updates/main/d/dnsmasq/dnsmasq_2.91-1+deb13u1_all.deb
Size: 69688
SHA256: 89620e344ada8405e904af3bb573ee40edb848761b79e01a9ea1f51fa9134fb8

Package: network-manager
Status: install ok installed
Priority: optional
Section: net
Installed-Size: 8584
Maintainer: Utopia Maintenance Team <pkg-utopia-maintainers@lists.alioth.debian.org>
Architecture: arm64
Version: 1.52.1-1+rpt4
Depends: libaudit1 (>= 1:2.2.1), libbluetooth3 (>= 5), libc6 (>= 2.38), libcurl3t64-gnutls (>= 7.24.0), libglib2.0-0t64 (>= 2.68.0), libgnutls30t64 (>= 3.7.2), libjansson4 (>= 2.14), libmm-glib0 (>= 1.10.0), libndp0 (>= 1.2), libnetplan1 (>= 0.106), libnewt0.52 (>= 0.52.25), libnm0 (= 1.52.1-1+rpt4), libpsl5t64 (>= 0.13.0), libreadline8t64 (>= 6.0), libselinux1 (>= 3.1~), libsystemd0 (>= 209), libteamdctl0 (>= 1.9), libudev1 (>= 183), netplan.io (>= 0.106~), default-dbus-system-bus | dbus-system-bus, adduser
Recommends: ppp, dnsmasq-base, modemmanager, wireless-regdb, wpasupplicant, libpam-systemd, polkitd, udev, network-manager-l10n
Suggests: libteam-utils, iptables
Breaks: ppp (>= 2.5.2-2~), ppp (<< 2.5.2-1+~)
Conffiles:
 /etc/NetworkManager/NetworkManager.conf 914f22205f2ed4d4bc84f3682ecd3153
Description: network management framework (daemon and userspace tools)
 NetworkManager is a system network service that manages your network devices
 and connections, attempting to keep active network connectivity when
 available. It manages ethernet, Wi-Fi, mobile broadband (WWAN), and PPPoE
 devices, and provides VPN integration with a variety of different VPN
 services.
 .
 This package provides the userspace daemons and a command line interface to
 interact with NetworkManager.
 .
 Optional dependencies:
  * ppp: Required for establishing dial-up connections (e.g. via GSM).
  * dnsmasq-base/iptables: Required for creating Ad-hoc connections and
    connection sharing.
  * libteam-utils: Network Team driver allows multiple network interfaces to be
    teamed together and act like a single one. This process is called "ethernet
    bonding", "channel teaming" or "link aggregation".
Description-md5: 
Homepage: https://networkmanager.dev/

Package: network-manager
Version: 1.52.1-1
Installed-Size: 8584
Maintainer: Utopia Maintenance Team <pkg-utopia-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libaudit1 (>= 1:2.2.1), libbluetooth3 (>= 5), libc6 (>= 2.38), libcurl3t64-gnutls (>= 7.24.0), libglib2.0-0t64 (>= 2.68.0), libgnutls30t64 (>= 3.7.2), libjansson4 (>= 2.14), libmm-glib0 (>= 1.10.0), libndp0 (>= 1.2), libnewt0.52 (>= 0.52.25), libnm0 (= 1.52.1-1), libpsl5t64 (>= 0.13.0), libreadline8t64 (>= 6.0), libselinux1 (>= 3.1~), libsystemd0 (>= 209), libteamdctl0 (>= 1.9), libudev1 (>= 183), default-dbus-system-bus | dbus-system-bus, adduser
Recommends: ppp, dnsmasq-base, modemmanager, wireless-regdb, wpasupplicant, libpam-systemd, polkitd, udev, network-manager-l10n
Suggests: libteam-utils, iptables
Breaks: ppp (>= 2.5.2-2~), ppp (<< 2.5.2-1+~)
Description-en: network management framework (daemon and userspace tools)
 NetworkManager is a system network service that manages your network devices
 and connections, attempting to keep active network connectivity when
 available. It manages ethernet, Wi-Fi, mobile broadband (WWAN), and PPPoE
 devices, and provides VPN integration with a variety of different VPN
 services.
 .
 This package provides the userspace daemons and a command line interface to
 interact with NetworkManager.
 .
 Optional dependencies:
  * ppp: Required for establishing dial-up connections (e.g. via GSM).
  * dnsmasq-base/iptables: Required for creating Ad-hoc connections and
    connection sharing.
  * libteam-utils: Network Team driver allows multiple network interfaces to be
    teamed together and act like a single one. This process is called "ethernet
    bonding", "channel teaming" or "link aggregation".
Description-md5: 2432aabb3349a7eaf785a0c8e978adcd
Homepage: https://networkmanager.dev/
Tag: implemented-in::c, interface::daemon, network::configuration,
 protocol::dhcp, protocol::ip, role::program, use::configuring
Section: net
Priority: optional
Filename: pool/main/n/network-manager/network-manager_1.52.1-1_arm64.deb
Size: 2049960
MD5sum: 8c863f4a5a833865ea13eb5b6b1ac853
SHA256: 97a91921a83199c35b847807c323e647483bef56353262cc39e52531bda61aa1

Package: g++
Source: gcc-defaults (1.220)
Version: 4:14.2.0-1
Installed-Size: 13
Maintainer: Debian GCC Maintainers <debian-gcc@lists.debian.org>
Architecture: arm64
Provides: c++-compiler
Depends: cpp (= 4:14.2.0-1), cpp-aarch64-linux-gnu (= 4:14.2.0-1), gcc (= 4:14.2.0-1), g++-14 (>= 14.2.0-6~), g++-aarch64-linux-gnu (= 4:14.2.0-1), gcc-14 (>= 14.2.0-6~)
Description-en: GNU C++ compiler
 This is the GNU C++ compiler, a fairly portable optimizing compiler for C++.
 .
 This is a dependency package providing the default GNU C++ compiler.
Description-md5: 4d44b18774ae5123b7c3f70d940cf655
Build-Essential: yes
Tag: devel::compiler, devel::lang:c, devel::lang:c++, devel::library,
 implemented-in::c, interface::commandline, role::devel-lib,
 role::dummy, role::metapackage, role::program, suite::gnu,
 works-with::software:source
Section: devel
Priority: optional
Filename: pool/main/g/gcc-defaults/g++_14.2.0-1_arm64.deb
Size: 1332
MD5sum: 004aea5ce3a9b5bb985bde7c175751d6
SHA256: e4b8f8fae7c838c40b9db29251b152c9af03a4d4463388d69efdda66c4e97e79

Package: gcc
Source: gcc-defaults (1.220)
Version: 4:14.2.0-1
Installed-Size: 36
Maintainer: Debian GCC Maintainers <debian-gcc@lists.debian.org>
Architecture: arm64
Provides: c-compiler
Depends: cpp (= 4:14.2.0-1), cpp-aarch64-linux-gnu (= 4:14.2.0-1), gcc-14 (>= 14.2.0-6~), gcc-aarch64-linux-gnu (= 4:14.2.0-1)
Recommends: libc6-dev | libc-dev
Suggests: gcc-multilib, make, manpages-dev, autoconf, automake, libtool, flex, bison, gdb, gcc-doc
Conflicts: gcc-doc (<< 1:2.95.3)
Description-en: GNU C compiler
 This is the GNU C compiler, a fairly portable optimizing compiler for C.
 .
 This is a dependency package providing the default GNU C compiler.
Description-md5: c7efd71c7c651a9ac8b2adf36b137790
Build-Essential: yes
Tag: devel::compiler, devel::lang:c, devel::library, implemented-in::c,
 interface::commandline, role::devel-lib, role::metapackage,
 role::program, suite::gnu, works-with::software:source
Section: devel
Priority: optional
Filename: pool/main/g/gcc-defaults/gcc_14.2.0-1_arm64.deb
Size: 5136
MD5sum: 3118deabc9b64d33934035d3fddfada1
SHA256: f543b52e29a6780a78c73cf08e551e8e524d623c1092c477cfd8beb5285a86f5

Package: haveged
Version: 1.9.19-12+deb13u1
Installed-Size: 122
Maintainer: Daniel Baumann <daniel@debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libhavege2 (>= 1.9.13)
Suggests: apparmor
Description-en: Linux entropy source using the HAVEGE algorithm
 haveged is a userspace entropy daemon which is not dependent upon the
 standard mechanisms for harvesting randomness for the system entropy
 pool. This is important in systems with high entropy needs or limited
 user interaction (e.g. headless servers).
 .
 haveged uses HAVEGE (HArdware Volatile Entropy Gathering and Expansion)
 to maintain a 1M pool of random bytes used to fill /dev/random
 whenever the supply of random bits in dev/random falls below the low
 water mark of the device.
 .
 More information about HAVEGE is available at
 http://www.irisa.fr/caps/projects/hipsor/
Description-md5: e29e090ec35dfe759c8580ce04904d0c
Homepage: https://issihosts.com/haveged/
Section: misc
Priority: optional
Filename: pool/updates/main/h/haveged/haveged_1.9.19-12+deb13u1_arm64.deb
Size: 37468
SHA256: 71e251120d267643bbbaeb012eb960ecbd109dba22d2eedb08f6194ccc35f6b2

Package: haveged
Version: 1.9.19-12
Installed-Size: 122
Maintainer: Daniel Baumann <daniel@debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libhavege2 (>= 1.9.13)
Suggests: apparmor
Description-en: Linux entropy source using the HAVEGE algorithm
 haveged is a userspace entropy daemon which is not dependent upon the
 standard mechanisms for harvesting randomness for the system entropy
 pool. This is important in systems with high entropy needs or limited
 user interaction (e.g. headless servers).
 .
 haveged uses HAVEGE (HArdware Volatile Entropy Gathering and Expansion)
 to maintain a 1M pool of random bytes used to fill /dev/random
 whenever the supply of random bits in dev/random falls below the low
 water mark of the device.
 .
 More information about HAVEGE is available at
 http://www.irisa.fr/caps/projects/hipsor/
Description-md5: e29e090ec35dfe759c8580ce04904d0c
Homepage: https://issihosts.com/haveged/
Tag: implemented-in::c, interface::daemon, role::program, scope::utility,
 security::cryptography
Section: misc
Priority: optional
Filename: pool/main/h/haveged/haveged_1.9.19-12_arm64.deb
Size: 37296
MD5sum: 543296356facb5fff8c2c89c67f35c32
SHA256: 92b85658d233da305f5be8a5534e21ad1acb3d102b4e566169164aaed872dec1

Package: hostapd
Source: wpa
Version: 2:2.10-24
Installed-Size: 2360
Maintainer: Debian wpasupplicant Maintainers <wpa@packages.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.34), libnl-3-200 (>= 3.2.7), libnl-genl-3-200 (>= 3.2.7), libnl-route-3-200 (>= 3.2.7), libssl3t64 (>= 3.0.0)
Pre-Depends: init-system-helpers (>= 1.54~)
Description-en: access point and authentication server for Wi-Fi and Ethernet
 IEEE 802.11 AP and IEEE 802.1X/WPA/WPA2/WPA3/EAP Authenticator
 .
 Originally, hostapd was an optional user space component for Host AP
 driver. It adds more features to the basic IEEE 802.11 management
 included in the kernel driver: using external RADIUS authentication
 server for MAC address based access control, IEEE 802.1X Authenticator
 and dynamic WEP keying, RADIUS accounting, WPA/WPA2/WPA3 (IEEE 802.11i/RSN)
 Authenticator and dynamic TKIP/CCMP keying.
 .
 The current version includes support for other drivers, an integrated
 EAP authenticator (i.e., allow full authentication without requiring
 an external RADIUS authentication server), and RADIUS authentication
 server for EAP authentication.
 .
 hostapd works with the following drivers:
 .
  * mac80211 based drivers with support for master mode [linux]
  * Host AP driver for Prism2/2.5/3 [linux]
  * Driver interface for FreeBSD net80211 layer [kfreebsd]
  * Any wired Ethernet driver for wired IEEE 802.1X authentication.
Description-md5: 257c9917c3f422bfd740e723bd810814
Multi-Arch: foreign
Homepage: https://w1.fi/wpa_supplicant/
Tag: implemented-in::c, interface::daemon, network::configuration,
 network::server, network::service, protocol::radius, role::program,
 security::authentication
Section: net
Priority: optional
Filename: pool/main/w/wpa/hostapd_2.10-24_arm64.deb
Size: 801636
MD5sum: 5427eb41d3764a0c889fc352001ca00e
SHA256: 0e36fa2d6fe79ae7fc9718ad5f6531eb4e710418fa337543f17315154dc8ab64

Package: iproute2
Version: 6.15.0-1
Installed-Size: 4208
Maintainer: Debian Kernel Team <debian-kernel@lists.debian.org>
Architecture: arm64
Replaces: iproute2-doc
Provides: arpd
Depends: debconf (>= 0.5) | debconf-2.0, libbpf1 (>= 1:0.6.0), libc6 (>= 2.38), libcap2 (>= 1:2.10), libdb5.3t64, libelf1t64 (>= 0.131), libmnl0 (>= 1.0.3-4~), libselinux1 (>= 3.1~), libtirpc3t64 (>= 1.0.2), libxtables12 (>= 1.6.0+snapshot20161117), libcap2-bin
Suggests: python3:any
Conflicts: arpd
Breaks: iproute2-doc
Description-en: networking and traffic control tools
 The iproute2 suite is a collection of utilities for networking and
 traffic control.
 .
 These tools communicate with the Linux kernel via the (rt)netlink
 interface, providing advanced features not available through the
 legacy net-tools commands 'ifconfig' and 'route'.
Description-md5: d10cc46ca4a9e5489b7d2c879fcfba17
Multi-Arch: foreign
Homepage: https://wiki.linuxfoundation.org/networking/iproute2
Tag: admin::configuring, implemented-in::c, interface::commandline,
 network::configuration, role::program, scope::utility, use::routing,
 works-with::network-traffic
Section: net
Priority: important
Filename: pool/main/i/iproute2/iproute2_6.15.0-1_arm64.deb
Size: 1049804
MD5sum: bebc7292a873ded6c0838cd9e8d27cac
SHA256: 6750637e683afeef92690c7a136bace6c277066d644aa0da0adc08e2d6785af6

Package: iptables
Version: 1.8.11-2
Installed-Size: 8438
Maintainer: Debian Netfilter Packaging Team <team+pkg-netfilter-team@tracker.debian.org>
Architecture: arm64
Depends: libip4tc2 (= 1.8.11-2), libip6tc2 (= 1.8.11-2), libxtables12 (= 1.8.11-2), netbase (>= 6.0), libc6 (>= 2.38), libmnl0 (>= 1.0.3-4~), libnetfilter-conntrack3 (>= 1.0.6), libnfnetlink0 (>= 1.0.2), libnftnl11 (>= 1.1.6)
Recommends: nftables
Suggests: firewalld, kmod
Description-en: administration tools for packet filtering and NAT
 The iptables/xtables framework has been replaced by nftables. You should
 consider migrating now.
 .
 iptables is the userspace command line program used to configure
 the Linux packet filtering and NAT ruleset. It is targeted towards systems
 and networks administrators.
 .
 This package contains several different utilities, the most important ones:
 .
 iptables-nft, iptables-nft-save, iptables-nft-restore (nft-based version)
 .
 iptables-legacy, iptables-legacy-save, iptables-legacy-restore (legacy version)
 .
 ip6tables-nft, ip6tables-nft-save, ip6tables-nft-restore (nft-based version)
 .
 ip6tables-legacy, ip6tables-legacy-save, ip6tables-legacy-restore (legacy
 version)
 .
 arptables-nft, arptables-nft-save, arptables-nft-restore (nft-based version)
 .
 ebtables-nft, ebtables-nft-save, ebtables-nft-restore (nft-based version)
Description-md5: dc4b91f4ed9a9f9fb4896c64ab1f7992
Multi-Arch: foreign
Homepage: https://www.netfilter.org/
Tag: admin::configuring, implemented-in::c, interface::commandline,
 network::firewall, protocol::ethernet, protocol::ip, protocol::tcp,
 protocol::udp, role::program, role::shared-lib, scope::utility,
 security::firewall, use::monitor, works-with::network-traffic
Section: net
Priority: optional
Filename: pool/main/i/iptables/iptables_1.8.11-2_arm64.deb
Size: 353592
MD5sum: 36b682be5e5555a5ad6662e7d21c4386
SHA256: 441a3c4b202f83cb1c2609c9eff768229ce991c2f49bea37416168028bc23e95

Package: iw
Source: iw (6.9-1)
Version: 6.9-1+b1
Installed-Size: 353
Maintainer: Debian Kernel Team <debian-kernel@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.34), libnl-3-200 (>= 3.2.7), libnl-genl-3-200 (>= 3.2.7)
Recommends: wireless-regdb
Description-en: tool for configuring Linux wireless devices
 This package contains the 'iw' command line tool which allows one to configure
 and show information about wireless devices.
 .
 iw is based on the nl80211 kernel interface and supports the majority of
 fairly recent hardware. The old tool iwconfig, which uses Wireless Extensions
 interface, is deprecated and it is strongly recommended to switch to iw and
 nl80211.
Description-md5: 21909f27b1c1b1fb5d8996e633b8332c
Multi-Arch: foreign
Homepage: https://wireless.wiki.kernel.org/en/users/documentation/iw
Tag: hardware::TODO, implemented-in::c, interface::commandline,
 network::configuration, role::program, use::configuring
Section: net
Priority: optional
Filename: pool/main/i/iw/iw_6.9-1+b1_arm64.deb
Size: 102332
MD5sum: 098c6b00699a0503211e4450b0e352ad
SHA256: dcacc4fb0a002b313effb1f5bb81adf14aca83eed9043bc97acf9e8b437c3d93

Package: libgtk-3-dev
Source: gtk+3.0
Version: 3.24.49-3
Installed-Size: 14088
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gir1.2-gdk-3.0-dev (= 3.24.49-3), gir1.2-gdkx11-3.0-dev (= 3.24.49-3), gir1.2-gtk-3.0-dev (= 3.24.49-3)
Depends: gir1.2-gtk-3.0 (= 3.24.49-3), libatk-bridge2.0-dev (>= 2.15.1), libatk1.0-dev (>= 2.35.1), libcairo2-dev (>= 1.14.0), libegl1-mesa-dev, libepoxy-dev (>= 1.0), libfontconfig-dev, libfribidi-dev (>= 0.19.7), libgdk-pixbuf-2.0-dev (>= 2.40.0), libglib2.0-dev (>= 2.57.2), libpango1.0-dev (>= 1.44.0), libwayland-dev (>= 1.23), libx11-dev, libxcomposite-dev, libxcursor-dev, libxdamage-dev, libxext-dev, libxfixes-dev, libxi-dev, libxinerama-dev, libxkbcommon-dev, libxrandr-dev, pkgconf, wayland-protocols (>= 1.41), gir1.2-atk-1.0-dev, gir1.2-cairo-1.0-dev, gir1.2-gdkpixbuf-2.0-dev, gir1.2-gio-2.0-dev, gir1.2-pango-1.0-dev, gir1.2-xlib-2.0-dev, libcloudproviders-dev (>= 0.3.2), libgtk-3-common (>= 3.24.49-3), libgtk-3-0t64 (= 3.24.49-3)
Suggests: libgtk-3-doc
Description-en: development files for the GTK library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the header and development files which are
 needed for building GTK applications.
Description-md5: 4fe57949589093654313cc79d6da8008
Multi-Arch: same
Homepage: https://www.gtk.org/
Tag: devel::lang:c, devel::library, implemented-in::c, interface::graphical,
 interface::x11, role::devel-lib, role::program, uitoolkit::gtk
Section: libdevel
Priority: optional
Filename: pool/main/g/gtk+3.0/libgtk-3-dev_3.24.49-3_arm64.deb
Size: 1129496
MD5sum: f4b7eb90a3d3b2735c73ca7eeeb5d7a6
SHA256: 83ee43ba00793fe87840e195097b00d087dad9a550f453ca53a36816f6a636aa

Package: libpng-dev
Source: libpng1.6
Version: 1.6.48-1+deb13u5
Installed-Size: 1053
Maintainer: Maintainers of libpng1.6 packages <libpng1.6@packages.debian.org>
Architecture: arm64
Replaces: libpng16-dev (<< 1.6.20-3), libpng16-devtools (<< 1.6.21-1)
Depends: libpng16-16t64 (= 1.6.48-1+deb13u5), zlib1g-dev
Conflicts: libpng12-0-dev, libpng12-dev, libpng2-dev, libpng3-dev
Breaks: libpng16-dev (<< 1.6.20-3), libpng16-devtools (<< 1.6.21-1)
Description-en: PNG library - development (version 1.6)
 libpng is a library implementing an interface for reading and writing
 PNG (Portable Network Graphics) format files.
 .
 This package contains the header and development files needed to build
 programs and packages using libpng.
Description-md5: 45b416ab6d5ce75a17d9b8dc7d29bbf2
Homepage: http://libpng.org/pub/png/libpng.html
Multi-Arch: same
Recommends: libpng-tools
Section: libdevel
Priority: optional
Filename: pool/updates/main/libp/libpng1.6/libpng-dev_1.6.48-1+deb13u5_arm64.deb
Size: 360892
SHA256: a212fde02b2930302edcc959eaa2079bb459def3a92741cc09f6f55c250b8ca0

Package: libqrencode-dev
Source: qrencode
Version: 4.1.1-2
Installed-Size: 52
Maintainer: NIIBE Yutaka <gniibe@fsij.org>
Architecture: arm64
Depends: libqrencode4 (= 4.1.1-2)
Description-en: QR Code encoding library -- development
 Libqrencode is a library for encoding data in a QR Code symbol, a kind of 2D
 symbology that can be scanned by handy terminals such as a mobile phone with
 CCD.  The capacity of QR Code is up to 7000 digits or 4000 characters, and has
 high robustness.
 .
 Libqrencode supports QR Code model 2, described in JIS (Japanese Industrial
 Standards) X0510:2004 or ISO/IEC 18004.
 .
 This package contains development files (a header, pkg-config settings, etc.)
Description-md5: 93e2c95a91a6edc73021b6efbd9ce45b
Multi-Arch: same
Homepage: https://fukuchi.org/works/qrencode/index.html.en
Tag: devel::lang:c, devel::lang:c++, devel::library, implemented-in::c,
 implemented-in::c++, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/q/qrencode/libqrencode-dev_4.1.1-2_arm64.deb
Size: 23256
MD5sum: 8685ec7d6321362b6d811cc99db875f2
SHA256: f58349ebbcbfb581c94289fd0f738f8f4e5d8e1978b6089f2e6ebe30b3bb655e

Package: make
Source: make-dfsg
Version: 4.4.1-2
Installed-Size: 1822
Maintainer: Stephen Kitt <skitt@debian.org>
Architecture: arm64
Replaces: make-guile
Depends: libc6 (>= 2.38)
Suggests: make-doc
Conflicts: make-guile
Description-en: utility for directing compilation
 GNU Make is a utility which controls the generation of executables
 and other target files of a program from the program's source
 files. It determines automatically which pieces of a large program
 need to be (re)created, and issues the commands to (re)create
 them. Make can be used to organize any task in which targets (files)
 are to be automatically updated based on input files whenever the
 corresponding input is newer --- it is not limited to building
 computer programs. Indeed, Make is a general purpose dependency
 solver.
Description-md5: 3ef13fe0be8e85cb535b13ff062ae8eb
Multi-Arch: allowed
Homepage: https://www.gnu.org/software/make/
Build-Essential: yes
Tag: devel::buildtools, implemented-in::c, interface::commandline,
 role::program, scope::utility, suite::gnu, works-with::software:source
Section: devel
Priority: optional
Filename: pool/main/m/make-dfsg/make_4.4.1-2_arm64.deb
Size: 452396
MD5sum: 27504deae28b21e28c58632d9387014a
SHA256: 043219839669c431def9bb410c4a827f115ee5bf377469d55c4ed905f81f73be

Package: pkg-config
Source: pkgconf
Version: 1.8.1-4
Installed-Size: 29
Maintainer: Andrej Shadura <andrewsh@debian.org>
Architecture: arm64
Depends: pkgconf (>= 1.8.1-4)
Description-en: manage compile and link flags for libraries (transitional package)
 pkgconf is an implementation of the pkg-config system, which helps to configure
 compiler and linker flags for development frameworks.
 .
 pkgconf is a replacement for pkg-config, providing additional functionality
 while also maintaining compatibility.
 .
 This package only provides a dependency link to the pkgconf package to help
 with package upgrades. It can be safely removed.
Description-md5: df0bd7e16369ac7330df23f92a214b3a
Multi-Arch: same
Homepage: http://pkgconf.org/
Tag: admin::configuring, devel::buildtools, interface::commandline,
 role::program, scope::utility
Section: devel
Priority: optional
Filename: pool/main/p/pkgconf/pkg-config_1.8.1-4_arm64.deb
Size: 13968
MD5sum: 97f02f90615af74304526935286a0160
SHA256: fef9662964fa4ff2ebbeefe076adffad79374f744274085c8ce931d5feb462a1

Package: procps
Version: 2:4.0.4-9
Installed-Size: 2975
Maintainer: Craig Small <csmall@debian.org>
Architecture: arm64
Replaces: manpages-de (<< 4.9.1-2), manpages-fr (<< 4.9.1-2), manpages-fr-extra (<< 20151231+nmu1), manpages-pl (<< 1:4.9.1-2)
Provides: watch
Depends: libc6 (>= 2.38), libncursesw6 (>= 6), libproc2-0 (>= 2:4.0.4), libsystemd0 (>= 254), libtinfo6 (>= 6), init-system-helpers (>= 1.29~)
Recommends: psmisc, linux-sysctl-defaults
Breaks: manpages-de (<< 4.9.1-2), manpages-fr (<< 4.9.1-2), manpages-fr-extra (<< 20151231+nmu1), manpages-pl (<< 1:4.9.1-2)
Description-en: /proc file system utilities
 This package provides command line and full screen utilities for browsing
 procfs, a "pseudo" file system dynamically generated by the kernel to
 provide information about the status of entries in its process table
 (such as whether the process is running, stopped, or a "zombie").
 .
 It contains free, kill, pkill, pgrep, pmap, ps, pwdx, skill, slabtop,
 snice, sysctl, tload, top, uptime, vmstat, w, and watch.
Description-md5: 943f3288c1aaa379fca73a3ff1a35278
Multi-Arch: foreign
Homepage: https://gitlab.com/procps-ng/procps
Tag: admin::monitoring, implemented-in::c, interface::commandline,
 interface::text-mode, role::program, scope::utility,
 uitoolkit::ncurses, use::checking, use::monitor,
 works-with::software:running
Section: admin
Priority: important
Filename: pool/main/p/procps/procps_4.0.4-9_arm64.deb
Size: 871348
MD5sum: 3e4fc385787b0a551600ee298aaa2d83
SHA256: 9afd4ad2e8da92322715114fb9555c63ce92f6c72bf72867e76ab2d6a7a3b541

Package: util-linux
Version: 2.41-5
Essential: yes
Installed-Size: 7453
Maintainer: Chris Hofstaedtler <zeha@debian.org>
Architecture: arm64
Replaces: hardlink
Provides: hardlink
Pre-Depends: libpam-modules, libpam-runtime, libblkid1 (= 2.41-5), libc6 (>= 2.41), libcap-ng0 (>= 0.7.9), libcrypt1 (>= 1:4.1.0), liblastlog2-2 (= 2.41-5), libmount1 (= 2.41-5), libpam0g (>= 0.99.7.1), libselinux1 (>= 3.1~), libsmartcols1 (= 2.41-5), libsystemd0, libtinfo6 (>= 6), libudev1 (>= 183), libuuid1 (= 2.41-5)
Recommends: sensible-utils
Suggests: dosfstools, kbd, util-linux-extra, util-linux-locales, wtmpdb
Conflicts: hardlink
Description-en: miscellaneous system utilities
 This package contains a number of important utilities, most of which
 are oriented towards maintenance of your system. Some of the more
 important utilities included in this package allow you to view kernel
 messages, create new filesystems, view block device information,
 interface with real time clock, etc.
Description-md5: 33d0291a69ffd307cfba295915df602a
Multi-Arch: foreign
Homepage: https://github.com/util-linux/util-linux
Tag: admin::configuring, admin::filesystem, admin::hardware,
 implemented-in::c, interface::commandline, interface::text-mode,
 role::program, scope::utility, uitoolkit::ncurses
Section: utils
Priority: required
Filename: pool/main/u/util-linux/util-linux_2.41-5_arm64.deb
Size: 1191312
MD5sum: 20fffec1635d1604b9fd118e47643aa5
SHA256: d336901e4c1aedf268837d41a4e1004faa9b7ad4f1e6763f01711b487a4c18ce

Package: gir1.2-gtk-3.0
Status: install ok installed
Priority: optional
Section: introspection
Installed-Size: 992
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: gtk+3.0
Version: 1:3.24.49-3+rpt8
Provides: gir1.2-gdk-3.0 (= 1:3.24.49-3+rpt8), gir1.2-gdkx11-3.0 (= 1:3.24.49-3+rpt8)
Depends: gir1.2-atk-1.0 (>= 2.35.1), gir1.2-cairo-1.0, gir1.2-gdkpixbuf-2.0 (>= 2.40.0), gir1.2-gio-2.0, gir1.2-pango-1.0 (>= 1.44.0), gir1.2-xlib-2.0, libgtk-3-0t64 (>= 3.24.36-2+rpt1), libgtk-3-common
Breaks: python-gi (<< 3.18), python3-gi (<< 3.18)
Description: GTK graphical user interface library -- gir bindings
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package can be used by other packages using the GIRepository format to
 generate dynamic bindings.
Description-md5: 
Homepage: https://www.gtk.org/

Package: gir1.2-gtk-3.0
Source: gtk+3.0
Version: 3.24.49-3
Installed-Size: 992
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gir1.2-gdk-3.0 (= 3.24.49-3), gir1.2-gdkx11-3.0 (= 3.24.49-3)
Depends: gir1.2-atk-1.0 (>= 2.35.1), gir1.2-cairo-1.0, gir1.2-gdkpixbuf-2.0 (>= 2.40.0), gir1.2-gio-2.0, gir1.2-pango-1.0 (>= 1.44.0), gir1.2-xlib-2.0, libgtk-3-0t64 (>= 3.24.30), libgtk-3-common
Breaks: python-gi (<< 3.18), python3-gi (<< 3.18)
Description-en: GTK graphical user interface library -- gir bindings
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package can be used by other packages using the GIRepository format to
 generate dynamic bindings.
Description-md5: 0e856cde3e86eb181a419da2e80d941c
Multi-Arch: same
Homepage: https://www.gtk.org/
Tag: role::shared-lib, uitoolkit::gtk
Section: introspection
Priority: optional
Filename: pool/main/g/gtk+3.0/gir1.2-gtk-3.0_3.24.49-3_arm64.deb
Size: 223804
MD5sum: 2dd3c918dc8e20d32061b931e949f0c8
SHA256: 33527b14bc2c4311ec3254f955c200949939dd0cbf327adf36f484e84ac9b039

Package: libatk-bridge2.0-dev
Source: at-spi2-core
Version: 2.56.2-1+deb13u1
Installed-Size: 34
Maintainer: Debian Accessibility Team <pkg-a11y-devel@alioth-lists.debian.net>
Architecture: arm64
Depends: libatk-bridge2.0-0t64 (= 2.56.2-1+deb13u1), libatk1.0-dev, libglib2.0-dev, libatspi2.0-dev (= 2.56.2-1+deb13u1)
Description-en: Development files for the AT-SPI 2 toolkit bridge
 These are the development files for libatk-bridge2.0, needed for
 compilation of programs which use it.
Description-md5: 178e73fa408e4d41e0478ebc5a88e6f6
Multi-Arch: same
Homepage: https://wiki.gnome.org/Accessibility
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/a/at-spi2-core/libatk-bridge2.0-dev_2.56.2-1+deb13u1_arm64.deb
Size: 10196
MD5sum: 4fd0226b0362abb1992774189a73faa1
SHA256: 80bf7aa7720423f22989fe1cee64339998bb94f477cd2e7c40de7ae662738f0b

Package: libatk1.0-dev
Source: at-spi2-core
Version: 2.56.2-1+deb13u1
Installed-Size: 1357
Maintainer: Debian Accessibility Team <pkg-a11y-devel@alioth-lists.debian.net>
Architecture: arm64
Replaces: gir-repository-dev
Provides: gir1.2-atk-1.0-dev (= 2.56.2-1+deb13u1)
Depends: gir1.2-atk-1.0 (= 2.56.2-1+deb13u1), gir1.2-gobject-2.0-dev, libatk1.0-0t64 (= 2.56.2-1+deb13u1), pkgconf, libglib2.0-dev
Description-en: Development files for the ATK accessibility toolkit
 ATK is a toolkit providing accessibility interfaces for applications or
 other toolkits. By implementing these interfaces, those other toolkits or
 applications can be used with tools such as screen readers, magnifiers, and
 other alternative input devices.
 .
 These are the development files for ATK, needed for compilation of
 programs or toolkits which use it.
Description-md5: 53650239fb69a38c98ea6ac0aaa4e43a
Multi-Arch: same
Homepage: https://wiki.gnome.org/Accessibility
Tag: devel::lang:c, devel::library, implemented-in::c, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/a/at-spi2-core/libatk1.0-dev_2.56.2-1+deb13u1_arm64.deb
Size: 106176
MD5sum: 6dea7eebcff5261cdc0788274a03717b
SHA256: 63aaeecd56fd9ace169807cbea0ff8decaf27f607ae7252a477f71be8906d398

Package: libcairo2-dev
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 235
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: libcairo-dev
Depends: libcairo-gobject2 (= 1.18.4-1+b1), libcairo-script-interpreter2 (= 1.18.4-1+b1), libcairo2 (= 1.18.4-1+b1), libfontconfig-dev, libfreetype-dev (>= 2.13), libglib2.0-dev, libpixman-1-dev, libpng-dev, libsm-dev, libx11-dev, libxcb-render0-dev, libxcb-shm0-dev, libxcb1-dev, libxext-dev, libxrender-dev
Suggests: libcairo2-doc
Description-en: Development files for the Cairo 2D graphics library
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the development libraries, header files needed by
 programs that want to compile with Cairo.
Description-md5: 07fe86d11452aa2efc887db335b46f58
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: devel::library, role::devel-lib, uitoolkit::gtk
Section: libdevel
Priority: optional
Filename: pool/main/c/cairo/libcairo2-dev_1.18.4-1+b1_arm64.deb
Size: 43392
MD5sum: 1b186c2b0af5b40aa7210029a42ac7b4
SHA256: d20b8c6a96d9c8df192c6c44218466951c5d95f9587af845c699582c94fd79a2

Package: libegl1-mesa-dev
Source: mesa
Version: 25.0.7-2
Installed-Size: 64
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libegl-dev, libglvnd-dev
Description-en: free implementation of the EGL API -- development files
 This package contains the development environment required for compiling
 programs against EGL native platform graphics interface library.
 EGL provides a platform-agnostic mechanism for creating rendering surfaces
 for use with other graphics libraries, such as OpenGL|ES.
 .
 This package provides the development environment for compiling programs
 against the EGL library.
Description-md5: f0976997100febbc0dde500dd9c87805
Multi-Arch: same
Homepage: https://mesa3d.org/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/m/mesa/libegl1-mesa-dev_25.0.7-2_arm64.deb
Size: 23772
MD5sum: e4a568372bbf907a06aa41959ea67fc5
SHA256: b91904d63e3a935a523f87b00871836f6e5e35e000d4e217abde1130003fdef3

Package: libepoxy-dev
Source: libepoxy
Version: 1.5.10-2
Installed-Size: 1648
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libegl-dev, libepoxy0 (= 1.5.10-2), libgl-dev
Description-en: OpenGL function pointer management library- development
 It hides the complexity of dlopen(), dlsym(), glXGetProcAddress(),
 eglGetProcAddress(), etc. from the app developer, with very little
 knowledge needed on their part.  They get to read GL specs and write
 code using undecorated function names like glCompileShader().
 .
 This package contains the development headers for the library found in
 libepoxy0. Non-developers likely have little use for this package.
Description-md5: e2ec7be5346c4a163b6eee417700fb09
Multi-Arch: same
Homepage: https://github.com/anholt/libepoxy
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libe/libepoxy/libepoxy-dev_1.5.10-2_arm64.deb
Size: 126684
MD5sum: cda0999bcd8065b3e3bb6d7f80e9074f
SHA256: c1beaac7a060fd581c1fa800e2457452ea6ab2bbcffdef1c39b5c1124a498e61

Package: libfontconfig-dev
Source: fontconfig
Version: 2.15.0-2.3
Installed-Size: 872
Maintainer: Debian freedesktop.org maintainers <pkg-freedesktop-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libfontconfig1-dev (<< 2.13.1-3)
Provides: libfontconfig1-dev (= 2.15.0-2.3)
Depends: libfontconfig1 (= 2.15.0-2.3), libexpat1-dev, libfreetype-dev (>= 2.8.1), uuid-dev, pkgconf
Description-en: generic font configuration library - development
 Fontconfig is a font configuration and customization library, which
 does not depend on the X Window System. It is designed to locate
 fonts within the system and select them according to requirements
 specified by applications.
 .
 This package contains the static libraries and headers needed for the
 development of applications using fontconfig.
Description-md5: 050db170deaa19847a8222ec11c75166
Multi-Arch: same
Homepage: https://www.freedesktop.org/wiki/Software/fontconfig/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/f/fontconfig/libfontconfig-dev_2.15.0-2.3_arm64.deb
Size: 411704
MD5sum: dd480346592d43c9081a3749e7611a37
SHA256: 900c6ec77004811e24ca5e014f663e910802ee505c3c29dbd93a8c8325085af8

Package: libfribidi-dev
Source: fribidi
Version: 1.0.16-1
Installed-Size: 291
Maintainer: Debian Hebrew Packaging Team <team+hebrew@tracker.debian.org>
Architecture: arm64
Depends: libfribidi0 (= 1.0.16-1)
Description-en: Development files for FreeBidi library
 FriBiDi is a BiDi algorithm implementation for Hebrew and/or Arabic
 languages.
 This package contains the header files and static libraries for the
 FriBidi C library.
Description-md5: 4dddf6b79d76d215e47387fa37ab5e90
Multi-Arch: same
Homepage: http://www.fribidi.org/
Tag: culture::arabic, culture::hebrew, devel::lang:c, devel::library,
 implemented-in::c, role::devel-lib, role::program, works-with::text,
 works-with::unicode
Section: libdevel
Priority: optional
Filename: pool/main/f/fribidi/libfribidi-dev_1.0.16-1_arm64.deb
Size: 65936
MD5sum: 548089ee67f4d4f75319d1e11d5419ec
SHA256: dd9a71b10f41fb79b54c653bd032fa07f8922547b55eef7fc17d1661da259537

Package: libgdk-pixbuf-2.0-dev
Source: gdk-pixbuf
Version: 2.42.12+dfsg-4+deb13u1
Installed-Size: 474
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gir1.2-gdkpixbuf-2.0-dev (= 2.42.12+dfsg-4+deb13u1), gir1.2-gdkpixdata-2.0-dev (= 2.42.12+dfsg-4+deb13u1)
Depends: gir1.2-gdkpixbuf-2.0 (= 2.42.12+dfsg-4+deb13u1), libgdk-pixbuf-2.0-0 (= 2.42.12+dfsg-4+deb13u1), libgdk-pixbuf2.0-bin (= 2.42.12+dfsg-4+deb13u1), libglib2.0-dev, libjpeg-dev, libpng-dev (<< 1.7), libtiff-dev, shared-mime-info, gir1.2-gio-2.0-dev, gir1.2-gmodule-2.0-dev
Description-en: GDK Pixbuf library (development files)
 The GDK Pixbuf library provides:
  - Image loading and saving facilities.
  - Fast scaling and compositing of pixbufs.
  - Simple animation loading (ie. animated GIFs)
 .
 This package contains the header files which are needed for using GDK Pixbuf.
Description-md5: 5aafdeaef76aa0707bd91e0f31424078
Homepage: https://www.gtk.org/
Multi-Arch: same
Section: libdevel
Priority: optional
Filename: pool/updates/main/g/gdk-pixbuf/libgdk-pixbuf-2.0-dev_2.42.12+dfsg-4+deb13u1_arm64.deb
Size: 52924
SHA256: 090f201e024be343ec86b2da6751b6442d9d78f97c9918362fa5ff42e12935a4

Package: libglib2.0-dev
Source: glib2.0
Version: 2.84.4-3~deb13u3
Installed-Size: 105
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libgio-2.0-dev (<< 2.83), libglib2.0-0-dbg (<< 2.51.4-1~)
Depends: girepository-tools (= 2.84.4-3~deb13u3), libgio-2.0-dev (= 2.84.4-3~deb13u3), libglib2.0-bin (= 2.84.4-3~deb13u3), libglib2.0-dev-bin (= 2.84.4-3~deb13u3)
Suggests: gir1.2-glib-2.0-dev, libglib2.0-doc
Breaks: libgio-2.0-dev (<< 2.83), libglib2.0-0-dbg (<< 2.51.4-1~)
Description-en: Development metapackage for the GLib family of libraries
 GLib is a library containing many useful C routines for things such
 as trees, hashes, lists, and strings.  It is a useful general-purpose
 C library used by projects such as GTK, GIMP, and GNOME.
 .
 This package provides most of the development headers, libraries and
 utilities needed to compile GLib programs, and in most cases is the
 most appropriate package to use as a build-dependency.
 For lower-level packages that are involved in architecture bootstrapping,
 consider switching dependencies to libgio-2.0-dev.
 .
 GObject-Introspection metadata for this library is not included here, and
 can be found in the gir1.2-glib-2.0-dev package.
Description-md5: 7ea731a217a4cf465ca10ffa4d3167ae
Multi-Arch: same
Homepage: https://gitlab.gnome.org/GNOME/glib
Tag: devel::lang:c, devel::library, implemented-in::c, interface::graphical,
 interface::x11, role::devel-lib, role::program, uitoolkit::gtk
Section: libdevel
Priority: optional
Filename: pool/main/g/glib2.0/libglib2.0-dev_2.84.4-3~deb13u3_arm64.deb
Size: 56364
MD5sum: f1773018e68d3d6049118b13a52df311
SHA256: 913883aa6452ddcfff3fd401459e1eb5f66353a0d30e50d16b1d3db87c4d9a1a

Package: libpango1.0-dev
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 1614
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gir1.2-pango-1.0-dev (= 1.56.3-1), gir1.2-pangocairo-1.0-dev (= 1.56.3-1), gir1.2-pangofc-1.0-dev (= 1.56.3-1), gir1.2-pangoft2-1.0-dev (= 1.56.3-1), gir1.2-pangoot-1.0-dev (= 1.56.3-1), gir1.2-pangoxft-1.0-dev (= 1.56.3-1)
Depends: gir1.2-pango-1.0 (= 1.56.3-1), libcairo2-dev (>= 1.18.0), libfontconfig-dev (>= 2.15.0), libfreetype-dev, libfribidi-dev, libglib2.0-dev (>= 2.80), libharfbuzz-dev (>= 8.4.0), libpango-1.0-0 (= 1.56.3-1), libpangocairo-1.0-0 (= 1.56.3-1), libpangoft2-1.0-0 (= 1.56.3-1), libpangoxft-1.0-0 (= 1.56.3-1), libsysprof-capture-4-dev (>= 3.38.0), libthai-dev, libx11-dev, libxft-dev, libxrender-dev, pango1.0-tools (= 1.56.3-1), pkgconf
Suggests: libpango1.0-doc
Description-en: Development files for the Pango
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the header files and some files needed for development
 with Pango.
Description-md5: 0f883ef601a4a2795f29e08f094ec275
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/p/pango1.0/libpango1.0-dev_1.56.3-1_arm64.deb
Size: 155512
MD5sum: f0c208430e4443aee3d9079d06707fb5
SHA256: 0d0aaeda95bfe691cb3d456361e83a112eb764f165957e752f5f2358d931ff48

Package: libwayland-dev
Source: wayland
Version: 1.23.1-3
Installed-Size: 620
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libwayland-client0 (= 1.23.1-3), libwayland-server0 (= 1.23.1-3), libwayland-cursor0 (= 1.23.1-3), libwayland-egl1 (= 1.23.1-3), libwayland-bin (= 1.23.1-3), libffi-dev
Suggests: libwayland-doc
Description-en: wayland compositor infrastructure - development files
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package contains the development headers for the Wayland libraries.
 Non-developers likely have little use for this package.
Description-md5: b6a54f87f98181416660d9c2f8532325
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/w/wayland/libwayland-dev_1.23.1-3_arm64.deb
Size: 73896
MD5sum: 60350d332e47fb887503a8f23742d78f
SHA256: 0f93e9f114479730d172c244289b983959159d22c1eeb954bead49a4e6072af2

Package: libx11-dev
Source: libx11
Version: 2:1.8.12-1
Installed-Size: 2803
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Replaces: x11proto-dev (<< 2019.2)
Depends: libx11-6 (= 2:1.8.12-1), libxau-dev, libxdmcp-dev, x11proto-dev (>= 2019.2-1), xtrans-dev, libxcb1-dev
Suggests: libx11-doc
Description-en: X11 client-side library (development headers)
 This package provides a client interface to the X Window System, otherwise
 known as 'Xlib'.  It provides a complete API for the basic functions of the
 window system.
 .
 This package contains the development headers for the library found in
 libx11-6. Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 https://gitlab.freedesktop.org/xorg/lib/libX11
Description-md5: f634d43d2be84f3b53cb251c69f05406
Multi-Arch: same
Tag: devel::lang:c, devel::library, implemented-in::c, role::devel-lib,
 x11::library
Section: libdevel
Priority: optional
Filename: pool/main/libx/libx11/libx11-dev_1.8.12-1_arm64.deb
Size: 883116
MD5sum: 20599f2b9acd31a7302333cabf4645e5
SHA256: 147ce590c806ed92d26fa8eaf74f2021043afcb2a828bfc72c4bca2d15df4131

Package: libxcomposite-dev
Source: libxcomposite
Version: 1:0.4.6-1
Installed-Size: 58
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxcomposite1 (= 1:0.4.6-1), libx11-dev, libxfixes-dev, x11proto-dev, libxext-dev
Description-en: X11 Composite extension library (development headers)
 libXcomposite provides an X Window System client interface to the Composite
 extension to the X protocol.
 .
 The Composite extension allows clients called compositing managers to control
 the final drawing of the screen.  Rendering is done into an off-screen buffer.
 .
 This package contains the development headers for the library found in
 libxcomposite1.  Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXcomposite
Description-md5: 6c12b730c4bb5b17bd24b60d9a59a12d
Multi-Arch: same
Tag: devel::library, role::devel-lib, x11::library
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxcomposite/libxcomposite-dev_0.4.6-1_arm64.deb
Size: 20244
MD5sum: 76c99b34a36fe51e96a36052411f552a
SHA256: bf161dd4c806971e8fe01d600a50a3433344d2113a29c67d2ed4d4c9ce6c2d06

Package: libxcursor-dev
Source: libxcursor
Version: 1:1.2.3-1
Installed-Size: 187
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxcursor1 (= 1:1.2.3-1), x11proto-dev, libx11-dev, libxrender-dev, libxfixes-dev
Description-en: X cursor management library (development files)
 Header files and a static version of the X cursor management library are
 provided by this package.
 .
 See the libxcursor1 package for further information.
Description-md5: 6d945f0733e812c326a50fb6989e8cde
Multi-Arch: same
Homepage: https://www.x.org
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxcursor/libxcursor-dev_1.2.3-1_arm64.deb
Size: 51860
MD5sum: d2cd735bff737a632fd14cd30f039e94
SHA256: 8af61c44c13a06818187c8bcf25b7e99b554413878a9a025629d0792dc4569e7

Package: libxdamage-dev
Source: libxdamage (1:1.1.6-1)
Version: 1:1.1.6-1+b2
Installed-Size: 38
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxdamage1 (= 1:1.1.6-1+b2), libx11-dev, libxfixes-dev, x11proto-dev
Description-en: X11 damaged region extension library (development headers)
 libXdamage provides an X Window System client interface to the DAMAGE
 extension to the X protocol.
 .
 The Damage extension provides for notification of when on-screen regions have
 been 'damaged' (altered).
 .
 This package contains the development headers for the library found in
 libxdamage1.  Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXdamage
Description-md5: f6757e2a643233758976bf0152b926d7
Multi-Arch: same
Homepage: https://www.x.org
Tag: devel::library, role::devel-lib, x11::library
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxdamage/libxdamage-dev_1.1.6-1+b2_arm64.deb
Size: 15468
MD5sum: 12cc52c8d977b2eba97c1e2e66495f16
SHA256: f54fd64bbfcea7f32bb92e2656390fddf2bba3fef73fee33b0fe68e8559b894c

Package: libxext-dev
Source: libxext (2:1.3.4-1)
Version: 2:1.3.4-1+b3
Installed-Size: 342
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxext6 (= 2:1.3.4-1+b3), x11proto-dev, libx11-dev
Suggests: libxext-doc
Description-en: X11 miscellaneous extensions library (development headers)
 libXext provides an X Window System client interface to several extensions to
 the X protocol.
 .
 The supported protocol extensions are:
  - DOUBLE-BUFFER (DBE), the Double Buffer extension;
  - DPMS, the VESA Display Power Management System extension;
  - Extended-Visual-Information (EVI), an extension for gathering extra
    information about the X server's visuals;
  - LBX, the Low Bandwidth X extension;
  - MIT-SHM, the MIT X client/server shared memory extension;
  - MIT-SUNDRY-NONSTANDARD, a miscellaneous extension by MIT;
  - Multi-Buffering, the multi-buffering and stereo display extension;
  - SECURITY, the X security extension;
  - SHAPE, the non-rectangular shaped window extension;
  - SYNC, the X synchronization extension;
  - TOG-CUP, the Open Group's Colormap Utilization extension;
  - XC-APPGROUP, the X Consortium's Application Group extension;
  - XC-MISC, the X Consortium's resource ID querying extension;
  - XTEST, the X test extension (this is one of two client-side
    implementations; the other is in the libXtst library, provided by the
    libxtst6 package);
 .
 libXext also provides a small set of utility functions to aid authors of
 client APIs for X protocol extensions.
 .
 This package contains the development headers for the library found in
 libxext6. Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXext
Description-md5: 9d497aabe7a8734879a278b8413e69c6
Multi-Arch: same
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxext/libxext-dev_1.3.4-1+b3_arm64.deb
Size: 104692
MD5sum: 94610c5758e30a09a36e7b18c1ccec27
SHA256: 8e4334abc63d18cb9074aa4571c8fa4aa43fced729fa9c2137179864bb4dd0f9

Package: libxfixes-dev
Source: libxfixes (1:6.0.0-2)
Version: 1:6.0.0-2+b4
Installed-Size: 73
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxfixes3 (= 1:6.0.0-2+b4), libx11-dev, x11proto-dev
Description-en: X11 miscellaneous 'fixes' extension library (development headers)
 libXfixes provides an X Window System client interface to the 'XFIXES'
 extension to the X protocol.
 .
 It provides support for Region types, and some cursor functions.
 .
 This package contains the development headers for the library found in
 libxfixes3.  Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXfixes
Description-md5: 5a65344d701bc29f7804bf45b42b7371
Multi-Arch: same
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxfixes/libxfixes-dev_6.0.0-2+b4_arm64.deb
Size: 22864
MD5sum: 884499d7f23e84dc8eb51239f25b9be6
SHA256: e74bfebdf2fda7e2d4ce82ea5e9f9affa0b32e3dff92432ab246d8424fe93371

Package: libxi-dev
Source: libxi
Version: 2:1.8.2-1
Installed-Size: 737
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxi6 (= 2:1.8.2-1), libx11-dev, libxext-dev, libxfixes-dev, x11proto-dev (>= 2021.5), xorg-sgml-doctools
Description-en: X11 Input extension library (development headers)
 libXi provides an X Window System client interface to the XINPUT
 extension to the X protocol.
 .
 The Input extension allows setup and configuration of multiple input devices,
 and hotplugging of input devices (to be added and removed on the fly).
 .
 This package contains the development headers for the library found in
 libxi6.  Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXi
Description-md5: 19f838bb11eb7de1cb4ae13186283239
Multi-Arch: same
Homepage: https://www.x.org/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxi/libxi-dev_1.8.2-1_arm64.deb
Size: 239708
MD5sum: b313e3d6596ae4cd5d57795b8e51e4a3
SHA256: 1dc1fa7078d6bf8874c64d33a4f568e2acd413e0eb2a15d54b3d134675f6619e

Package: libxinerama-dev
Source: libxinerama (2:1.1.4-3)
Version: 2:1.1.4-3+b4
Installed-Size: 52
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxinerama1 (= 2:1.1.4-3+b4), libx11-dev, libxext-dev, x11proto-dev
Description-en: X11 Xinerama extension library (development headers)
 libXinerama provides an X Window System client interface to the XINERAMA
 extension to the X protocol.
 .
 The Xinerama (also known as panoramiX) extension allows for multiple screens
 attached to a single display to be treated as belonging together, and to give
 desktop applications a better idea of the monitor layout.
 .
 This package contains the development headers for the library found in
 libxinerama1.  Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXinerama
Description-md5: 2efd4db97130bfd4a9ddc036f4e668d9
Multi-Arch: same
Tag: devel::library, role::devel-lib, x11::library
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxinerama/libxinerama-dev_1.1.4-3+b4_arm64.deb
Size: 18416
MD5sum: 97f87707f3dae04a8eb1a42cfb45eaae
SHA256: 7f0e9d4e76c71e1ec435a315b9bbf7ce1a23eabd026762beb088f8f84517d4e4

Package: libxkbcommon-dev
Source: libxkbcommon
Version: 1.7.0-2
Installed-Size: 357
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxkbcommon0 (= 1.7.0-2)
Description-en: library interface to the XKB compiler - development files
 xkbcommon is a library to handle keyboard descriptions, including loading them
 from disk, parsing them and handling their state. It's mainly meant for client
 toolkits, window systems, and other system applications; currently that
 includes Wayland, kmscon, GTK+, Clutter, and more.
 .
 This package contains the development headers for the library found in
 libxkbcommon0. Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 https://github.com/xkbcommon/libxkbcommon.git
Description-md5: ef653ec7ae2c3cecbf4869d7f5fe0694
Multi-Arch: same
Homepage: https://www.xkbcommon.org/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxkbcommon/libxkbcommon-dev_1.7.0-2_arm64.deb
Size: 53640
MD5sum: 77550fd230a6a942271774ac95f0f38e
SHA256: 12bb0dda37d0314d0a1f3f3ba88a0efbdd5a1ac1cb78c9feb42fce04aa7b7dec

Package: libxrandr-dev
Source: libxrandr (2:1.5.4-1)
Version: 2:1.5.4-1+b3
Installed-Size: 148
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxrandr2 (= 2:1.5.4-1+b3), libx11-dev, libxext-dev, x11proto-dev, libxrender-dev
Description-en: X11 RandR extension library (development headers)
 libXrandr provides an X Window System client interface to the RandR
 extension to the X protocol.
 .
 The RandR extension allows for run-time configuration of display attributes
 such as resolution, rotation, and reflection.
 .
 This package contains the development headers for the library found in
 libxrandr2.  Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 https://gitlab.freedesktop.org/xorg/lib/libXrandr
Description-md5: eded80b6ca36f084afa79e94643b9780
Multi-Arch: same
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxrandr/libxrandr-dev_1.5.4-1+b3_arm64.deb
Size: 44520
MD5sum: 52df4790cb425fbf423144f1c4ea2d63
SHA256: d664c2210c38fd821cd4115e66411db6e02e0e42e684c04b274025f3a7150c54

Package: pkgconf
Version: 1.8.1-4
Installed-Size: 65
Maintainer: Andrej Shadura <andrewsh@debian.org>
Architecture: arm64
Replaces: pkg-config (<< 1.8)
Provides: pkg-config (= 1.8.1-4)
Depends: pkgconf-bin (>= 1.8.1-4)
Breaks: pkg-config (<< 1.8)
Description-en: manage compile and link flags for libraries
 pkgconf is an implementation of the pkg-config system, which helps to configure
 compiler and linker flags for development frameworks.
 .
 pkgconf is a replacement for pkg-config, providing additional functionality
 while also maintaining compatibility.
Description-md5: 8cd47ef691944eb5a1949f6c5239e1e8
Multi-Arch: same
Homepage: http://pkgconf.org/
Section: devel
Priority: optional
Filename: pool/main/p/pkgconf/pkgconf_1.8.1-4_arm64.deb
Size: 26148
MD5sum: d448cda6841ad78b73ebdfba9894a08c
SHA256: aaf89947e9a5a6d980d14f43dfde8d0ad4e869b5cd33567321ca8baeb7ee7740

Package: wayland-protocols
Version: 1.44-1
Installed-Size: 1062
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: all
Description-en: wayland compositor protocols
 Wayland protocols that add functionality not available in the Wayland core
 protocol. Such protocols either add completely new functionality, or extend
 the functionality of some other protocol either in Wayland core, or some other
 protocol in wayland-protocols.
Description-md5: 54eb65f80319460bda31d074dfcb2889
Multi-Arch: foreign
Homepage: https://wayland.freedesktop.org/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/w/wayland-protocols/wayland-protocols_1.44-1_all.deb
Size: 125132
MD5sum: e52aa0ef693ae8e448ace35e8464b197
SHA256: 3bbe8044f92fbf6822039064764d1d4b3a1dbb931083ab40ea189c9fd1d7a04f

Package: libcloudproviders-dev
Source: libcloudproviders
Version: 0.3.6-2
Installed-Size: 238
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gir1.2-cloudproviders-0.3-dev (= 0.3.6-2)
Depends: libcloudproviders0 (= 0.3.6-2), libglib2.0-dev, gir1.2-cloudproviders-0.3.0 (= 0.3.6-2), gir1.2-gio-2.0-dev, gir1.2-glib-2.0-dev
Suggests: libcloudproviders-doc
Description-en: cloud provider library - development files
 libcloudproviders is a glib based library that makes it easier to implement
 a cloud provider server or client.
 .
 libcloudproviders also provides a DBus API that allows cloud storage sync
 clients to expose their services. Clients such as file managers and desktop
 environments can then provide integrated access to the cloud providers
 services.
 .
 This package contains the development files.
Description-md5: 23f6fd2d428a71fbd30126a50523c2c0
Multi-Arch: same
Homepage: https://gnome.pages.gitlab.gnome.org/libcloudproviders/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libc/libcloudproviders/libcloudproviders-dev_0.3.6-2_arm64.deb
Size: 17324
MD5sum: 0f2f8e00614c3e94cc5193af04596d0d
SHA256: e1293f878eb0d1f530e7b7a307a340784ae7f8b7c01383fb9d776fccfb3f31b7

Package: libgtk-3-common
Status: install ok installed
Priority: optional
Section: misc
Installed-Size: 30916
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Multi-Arch: foreign
Source: gtk+3.0
Version: 1:3.24.49-3+rpt8
Replaces: libgtk-3-dev (<< 1:3.24.30-3~)
Depends: dconf-gsettings-backend | gsettings-backend
Recommends: libgtk-3-0t64
Breaks: libgtk-3-dev (<< 1:3.24.30-3~)
Conffiles:
 /etc/gtk-3.0/im-multipress.conf c358838e1789c1d4e6da7f525fc922cf
Description: common files for the GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the common files which the libraries need.
Description-md5: 
Homepage: https://www.gtk.org/

Package: libgtk-3-common
Source: gtk+3.0
Version: 3.24.49-3
Installed-Size: 30916
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Replaces: libgtk-3-dev (<< 3.24.30-3~)
Depends: dconf-gsettings-backend | gsettings-backend
Recommends: libgtk-3-0t64
Breaks: libgtk-3-dev (<< 3.24.30-3~)
Description-en: common files for the GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the common files which the libraries need.
Description-md5: 80ace64c76aad30366eb036871cfaf48
Multi-Arch: foreign
Homepage: https://www.gtk.org/
Tag: role::app-data, uitoolkit::gtk, x11::theme
Section: misc
Priority: optional
Filename: pool/main/g/gtk+3.0/libgtk-3-common_3.24.49-3_all.deb
Size: 4908188
MD5sum: d137148698999b9be3864e1301ee9e0c
SHA256: 9161bd6b9933384073ac5bacd6a3bb1e2998877a605411d73041fb0b7fadd605

Package: libgtk-3-0t64
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 11248
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: gtk+3.0
Version: 1:3.24.49-3+rpt8
Replaces: libgtk-3-0 (<< 1:3.24.41-1.1)
Provides: gtk3-binver-3.0.0, libgtk-3-0 (= 1:3.24.49-3+rpt8)
Depends: adwaita-icon-theme, hicolor-icon-theme, shared-mime-info, libatk-bridge2.0-0t64 (>= 2.15.1), libatk1.0-0t64 (>= 2.35.1), libc6 (>= 2.38), libcairo-gobject2 (>= 1.14.0), libcairo2 (>= 1.14.0), libcloudproviders0 (>= 0.3.2), libcolord2 (>= 0.1.10), libcups2t64 (>= 1.7.0), libepoxy0 (>= 1.4.3), libfontconfig1 (>= 2.12.6), libfribidi0 (>= 0.19.7), libgdk-pixbuf-2.0-0 (>= 2.40.0), libglib2.0-0t64 (>= 2.78.0), libharfbuzz0b (>= 2.2.0), libpango-1.0-0 (>= 1.45.5), libpangocairo-1.0-0 (>= 1.44.0), libpangoft2-1.0-0 (>= 1.44.0), libwayland-client0 (>= 1.23), libwayland-cursor0 (>= 1.23), libwayland-egl1 (>= 1.23), libx11-6 (>= 2:1.4.99.1), libxcomposite1 (>= 1:0.4.6), libxcursor1 (>> 1.1.2), libxdamage1 (>= 1:1.1), libxext6, libxfixes3, libxi6 (>= 2:1.2.99.4), libxinerama1 (>= 2:1.1.4), libxkbcommon0 (>= 0.5.0), libxrandr2 (>= 2:1.5.0), libgtk-3-common (>= 1:3.24.49-3+rpt8)
Recommends: libgtk-3-bin, librsvg2-common
Suggests: gvfs
Breaks: libgtk-3-0 (<< 1:3.24.41-1.1), libgtk-layer-shell0 (<< 0.9.0)
Description: GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the shared libraries.
Description-md5: 
Homepage: https://www.gtk.org/

Package: libgtk-3-0t64
Source: gtk+3.0
Version: 3.24.49-3
Installed-Size: 11248
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libgtk-3-0 (<< 3.24.41-1.1)
Provides: gtk3-binver-3.0.0, libgtk-3-0 (= 3.24.49-3)
Depends: adwaita-icon-theme, hicolor-icon-theme, shared-mime-info, libatk-bridge2.0-0t64 (>= 2.15.1), libatk1.0-0t64 (>= 2.35.1), libc6 (>= 2.38), libcairo-gobject2 (>= 1.14.0), libcairo2 (>= 1.14.0), libcloudproviders0 (>= 0.3.2), libcolord2 (>= 0.1.10), libcups2t64 (>= 1.7.0), libepoxy0 (>= 1.4.3), libfontconfig1 (>= 2.12.6), libfribidi0 (>= 0.19.7), libgdk-pixbuf-2.0-0 (>= 2.40.0), libglib2.0-0t64 (>= 2.78.0), libharfbuzz0b (>= 2.2.0), libpango-1.0-0 (>= 1.45.5), libpangocairo-1.0-0 (>= 1.44.0), libpangoft2-1.0-0 (>= 1.44.0), libwayland-client0 (>= 1.23), libwayland-cursor0 (>= 1.23), libwayland-egl1 (>= 1.23), libx11-6 (>= 2:1.4.99.1), libxcomposite1 (>= 1:0.4.6), libxcursor1 (>> 1.1.2), libxdamage1 (>= 1:1.1), libxext6, libxfixes3, libxi6 (>= 2:1.2.99.4), libxinerama1 (>= 2:1.1.4), libxkbcommon0 (>= 0.5.0), libxrandr2 (>= 2:1.5.0), libgtk-3-common (>= 3.24.49-3)
Recommends: libgtk-3-bin, librsvg2-common
Suggests: gvfs
Breaks: libgtk-3-0 (<< 3.24.41-1.1), libgtk-layer-shell0 (<< 0.9.0)
Description-en: GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the shared libraries.
Description-md5: 02e4be37fe9843eb98242e33800e4fb6
Multi-Arch: same
Homepage: https://www.gtk.org/
Section: libs
Priority: optional
Filename: pool/main/g/gtk+3.0/libgtk-3-0t64_3.24.49-3_arm64.deb
Size: 2564512
MD5sum: 49b7252df1e00628a3d1e09cc1673fda
SHA256: 84f5dfbeadf9fc8c1e12f18a2010b1cce45481aba5c3db427d98d6601d95ec82

Package: libcairo-gobject2
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 220
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: cairo
Version: 1.18.4-1+rpt1
Depends: libcairo2 (= 1.18.4-1+rpt1), libglib2.0-0t64 (>= 2.68.0)
Description: Cairo 2D vector graphics library (GObject library)
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the GObject library, providing wrapper GObject types
 for all cairo types.
Description-md5: 
Homepage: https://cairographics.org/

Package: libcairo-gobject2
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 221
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libcairo2 (= 1.18.4-1+b1), libglib2.0-0t64 (>= 2.68.0)
Description-en: Cairo 2D vector graphics library (GObject library)
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the GObject library, providing wrapper GObject types
 for all cairo types.
Description-md5: 690c62a0186843ab13a2bea51f0b7609
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/c/cairo/libcairo-gobject2_1.18.4-1+b1_arm64.deb
Size: 130204
MD5sum: 00d6e035deb0b900ee8cd2b9b6d3a9e0
SHA256: 470185fcc3aa8e3fea4e0108bc842ce9179918da44d4d0cf7d67598d3470fd1a

Package: libcairo-script-interpreter2
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 240
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: cairo
Version: 1.18.4-1+rpt1
Depends: libc6 (>= 2.29), libcairo2 (= 1.18.4-1+rpt1), libfontconfig1 (>= 2.12.6), libfreetype6 (>= 2.2.1), liblzo2-2 (>= 2.02), zlib1g (>= 1:1.1.4)
Description: Cairo 2D vector graphics library (script interpreter)
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the script interpreter for executing and manipulating
 cairo execution traces.
Description-md5: 
Homepage: https://cairographics.org/

Package: libcairo-script-interpreter2
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 241
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.29), libcairo2 (= 1.18.4-1+b1), libfontconfig1 (>= 2.12.6), libfreetype6 (>= 2.2.1), liblzo2-2 (>= 2.02), zlib1g (>= 1:1.1.4)
Description-en: Cairo 2D vector graphics library (script interpreter)
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the script interpreter for executing and manipulating
 cairo execution traces.
Description-md5: 71ce9610c387c64e3ad3bbd60d4de9a9
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/c/cairo/libcairo-script-interpreter2_1.18.4-1+b1_arm64.deb
Size: 57372
MD5sum: 91a55f48f4956e18c8d7ab0822cb41a2
SHA256: fc18434e2f046c14a08e86175e23976c5046edb27f82fb1b66be50457bad54b0

Package: libcairo2
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 1346
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: cairo
Version: 1.18.4-1+rpt1
Depends: libc6 (>= 2.38), libfontconfig1 (>= 2.12.6), libfreetype6 (>= 2.11.1), libpixman-1-0 (>= 0.40.0), libpng16-16t64 (>= 1.6.46), libx11-6, libxcb-render0, libxcb-shm0, libxcb1 (>= 1.6), libxext6, libxrender1, zlib1g (>= 1:1.1.4)
Description: Cairo 2D vector graphics library
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends. Paths consist
 of line segments and cubic splines and can be rendered at any width
 with various join and cap styles. All colors may be specified with
 optional translucence (opacity/alpha) and combined using the
 extended Porter/Duff compositing algebra as found in the X Render
 Extension.
 .
 Cairo exports a stateful rendering API similar in spirit to the path
 construction, text, and painting operators of PostScript, (with the
 significant addition of translucence in the imaging model). When
 complete, the API is intended to support the complete imaging model of
 PDF 1.4.
 .
 This package contains the shared libraries.
Description-md5: 
Homepage: https://cairographics.org/

Package: libcairo2
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 1347
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libfontconfig1 (>= 2.12.6), libfreetype6 (>= 2.11.1), libpixman-1-0 (>= 0.40.0), libpng16-16t64 (>= 1.6.46), libx11-6, libxcb-render0, libxcb-shm0, libxcb1 (>= 1.6), libxext6, libxrender1, zlib1g (>= 1:1.1.4)
Description-en: Cairo 2D vector graphics library
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends. Paths consist
 of line segments and cubic splines and can be rendered at any width
 with various join and cap styles. All colors may be specified with
 optional translucence (opacity/alpha) and combined using the
 extended Porter/Duff compositing algebra as found in the X Render
 Extension.
 .
 Cairo exports a stateful rendering API similar in spirit to the path
 construction, text, and painting operators of PostScript, (with the
 significant addition of translucence in the imaging model). When
 complete, the API is intended to support the complete imaging model of
 PDF 1.4.
 .
 This package contains the shared libraries.
Description-md5: e2ef28df05b26dc2de1ac1f3a201f234
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/c/cairo/libcairo2_1.18.4-1+b1_arm64.deb
Size: 483084
MD5sum: cbdbd886c671fe7577c03cf6c243241b
SHA256: de0e190f4566b51942387fb84fe85f064d23da896b8e2080930d53879a11630d

Package: libfontconfig-dev
Source: fontconfig
Version: 2.15.0-2.3
Installed-Size: 872
Maintainer: Debian freedesktop.org maintainers <pkg-freedesktop-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libfontconfig1-dev (<< 2.13.1-3)
Provides: libfontconfig1-dev (= 2.15.0-2.3)
Depends: libfontconfig1 (= 2.15.0-2.3), libexpat1-dev, libfreetype-dev (>= 2.8.1), uuid-dev, pkgconf
Description-en: generic font configuration library - development
 Fontconfig is a font configuration and customization library, which
 does not depend on the X Window System. It is designed to locate
 fonts within the system and select them according to requirements
 specified by applications.
 .
 This package contains the static libraries and headers needed for the
 development of applications using fontconfig.
Description-md5: 050db170deaa19847a8222ec11c75166
Multi-Arch: same
Homepage: https://www.freedesktop.org/wiki/Software/fontconfig/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/f/fontconfig/libfontconfig-dev_2.15.0-2.3_arm64.deb
Size: 411704
MD5sum: dd480346592d43c9081a3749e7611a37
SHA256: 900c6ec77004811e24ca5e014f663e910802ee505c3c29dbd93a8c8325085af8

Package: libfreetype-dev
Source: freetype
Version: 2.13.3+dfsg-1+deb13u1
Installed-Size: 2157
Maintainer: Hugh McMaster <hmc@debian.org>
Architecture: arm64
Replaces: libfreetype6-dev (<< 2.10.1)
Provides: libfreetype6-dev (= 2.13.3+dfsg-1+deb13u1)
Depends: libfreetype6 (= 2.13.3+dfsg-1+deb13u1), libbrotli-dev, libbz2-dev, libc6-dev | libc-dev, libpng-dev, zlib1g-dev | libz-dev
Suggests: freetype2-doc (= 2.13.3+dfsg-1+deb13u1)
Breaks: libfreetype6-dev (<< 2.10.1)
Description-en: FreeType 2 font engine, development files
 The FreeType project is a team of volunteers who develop free,
 portable and high-quality software solutions for digital typography.
 They specifically target embedded systems and focus on providing small,
 efficient and ubiquitous products.
 .
 This package contains all of the supplementary files you need to develop your
 own programs using the FreeType 2 library.
Description-md5: 8875ea8826893bae306fe23dfd81f96f
Homepage: https://freetype.org
Multi-Arch: same
Section: libdevel
Priority: optional
Filename: pool/updates/main/f/freetype/libfreetype-dev_2.13.3+dfsg-1+deb13u1_arm64.deb
Size: 599544
SHA256: 967117e243f1ac18cb822db246ff6c4f482fd272e89ea8b3b7760871ca74b3fe

Package: libglib2.0-dev
Source: glib2.0
Version: 2.84.4-3~deb13u3
Installed-Size: 105
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libgio-2.0-dev (<< 2.83), libglib2.0-0-dbg (<< 2.51.4-1~)
Depends: girepository-tools (= 2.84.4-3~deb13u3), libgio-2.0-dev (= 2.84.4-3~deb13u3), libglib2.0-bin (= 2.84.4-3~deb13u3), libglib2.0-dev-bin (= 2.84.4-3~deb13u3)
Suggests: gir1.2-glib-2.0-dev, libglib2.0-doc
Breaks: libgio-2.0-dev (<< 2.83), libglib2.0-0-dbg (<< 2.51.4-1~)
Description-en: Development metapackage for the GLib family of libraries
 GLib is a library containing many useful C routines for things such
 as trees, hashes, lists, and strings.  It is a useful general-purpose
 C library used by projects such as GTK, GIMP, and GNOME.
 .
 This package provides most of the development headers, libraries and
 utilities needed to compile GLib programs, and in most cases is the
 most appropriate package to use as a build-dependency.
 For lower-level packages that are involved in architecture bootstrapping,
 consider switching dependencies to libgio-2.0-dev.
 .
 GObject-Introspection metadata for this library is not included here, and
 can be found in the gir1.2-glib-2.0-dev package.
Description-md5: 7ea731a217a4cf465ca10ffa4d3167ae
Multi-Arch: same
Homepage: https://gitlab.gnome.org/GNOME/glib
Tag: devel::lang:c, devel::library, implemented-in::c, interface::graphical,
 interface::x11, role::devel-lib, role::program, uitoolkit::gtk
Section: libdevel
Priority: optional
Filename: pool/main/g/glib2.0/libglib2.0-dev_2.84.4-3~deb13u3_arm64.deb
Size: 56364
MD5sum: f1773018e68d3d6049118b13a52df311
SHA256: 913883aa6452ddcfff3fd401459e1eb5f66353a0d30e50d16b1d3db87c4d9a1a

Package: libpixman-1-dev
Source: pixman
Version: 0.44.0-3
Installed-Size: 67
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libpixman-1-0 (= 0.44.0-3)
Description-en: pixel-manipulation library for X and cairo (development files)
 Development libraries, header files and documentation needed by
 programs that want to compile with the Cairo/X pixman library.
Description-md5: 2f64070b43fb7746f0a51fb4de195746
Multi-Arch: same
Homepage: http://pixman.org/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/p/pixman/libpixman-1-dev_0.44.0-3_arm64.deb
Size: 11376
MD5sum: b4764580c728f1205415461248cc3109
SHA256: a67bac90c818ed9865178dca7261a5c907c660ef8cf3106137965e9c3b69c6b4

Package: libpng-dev
Source: libpng1.6
Version: 1.6.48-1+deb13u5
Installed-Size: 1053
Maintainer: Maintainers of libpng1.6 packages <libpng1.6@packages.debian.org>
Architecture: arm64
Replaces: libpng16-dev (<< 1.6.20-3), libpng16-devtools (<< 1.6.21-1)
Depends: libpng16-16t64 (= 1.6.48-1+deb13u5), zlib1g-dev
Conflicts: libpng12-0-dev, libpng12-dev, libpng2-dev, libpng3-dev
Breaks: libpng16-dev (<< 1.6.20-3), libpng16-devtools (<< 1.6.21-1)
Description-en: PNG library - development (version 1.6)
 libpng is a library implementing an interface for reading and writing
 PNG (Portable Network Graphics) format files.
 .
 This package contains the header and development files needed to build
 programs and packages using libpng.
Description-md5: 45b416ab6d5ce75a17d9b8dc7d29bbf2
Homepage: http://libpng.org/pub/png/libpng.html
Multi-Arch: same
Recommends: libpng-tools
Section: libdevel
Priority: optional
Filename: pool/updates/main/libp/libpng1.6/libpng-dev_1.6.48-1+deb13u5_arm64.deb
Size: 360892
SHA256: a212fde02b2930302edcc959eaa2079bb459def3a92741cc09f6f55c250b8ca0

Package: libsm-dev
Source: libsm
Version: 2:1.2.6-1
Installed-Size: 114
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libsm6 (= 2:1.2.6-1), x11proto-dev, libice-dev (>= 1:1.0.0-1), uuid-dev
Suggests: libsm-doc
Description-en: X11 Session Management library (development headers)
 This package provides the main interface to the X11 Session Management
 library, which allows for applications to both manage sessions, and make use
 of session managers to save and restore their state for later use.
 .
 This package contains the development headers for the library found in libsm6.
 Non-developers likely have little use for this package.
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libSM
Description-md5: 315b1ee40d5f96506049fbd2cf5ce7ee
Multi-Arch: same
Homepage: https://www.x.org
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libs/libsm/libsm-dev_1.2.6-1_arm64.deb
Size: 40200
MD5sum: 73e5a56d0f850399b86988edfa22d223
SHA256: c0e18f50e25e158a949a66651a85912c74513dc534b2aa6d7c34fdd7e0667ca4

Package: libx11-dev
Source: libx11
Version: 2:1.8.12-1
Installed-Size: 2803
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Replaces: x11proto-dev (<< 2019.2)
Depends: libx11-6 (= 2:1.8.12-1), libxau-dev, libxdmcp-dev, x11proto-dev (>= 2019.2-1), xtrans-dev, libxcb1-dev
Suggests: libx11-doc
Description-en: X11 client-side library (development headers)
 This package provides a client interface to the X Window System, otherwise
 known as 'Xlib'.  It provides a complete API for the basic functions of the
 window system.
 .
 This package contains the development headers for the library found in
 libx11-6. Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 https://gitlab.freedesktop.org/xorg/lib/libX11
Description-md5: f634d43d2be84f3b53cb251c69f05406
Multi-Arch: same
Tag: devel::lang:c, devel::library, implemented-in::c, role::devel-lib,
 x11::library
Section: libdevel
Priority: optional
Filename: pool/main/libx/libx11/libx11-dev_1.8.12-1_arm64.deb
Size: 883116
MD5sum: 20599f2b9acd31a7302333cabf4645e5
SHA256: 147ce590c806ed92d26fa8eaf74f2021043afcb2a828bfc72c4bca2d15df4131

Package: libxcb-render0-dev
Source: libxcb (1.17.0-2)
Version: 1.17.0-2+b1
Installed-Size: 288
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxcb-render0 (= 1.17.0-2+b1), libxcb1-dev
Description-en: X C Binding, render extension, development files
 This package contains the header and library files needed to build software
 using libxcb-render, the render extension for the X C Binding.
 .
 The XCB library provides an interface to the X Window System protocol,
 designed to replace the Xlib interface.  XCB provides several advantages over
 Xlib:
 .
  * Size: small library and lower memory footprint
  * Latency hiding: batch several requests and wait for the replies later
  * Direct protocol access: one-to-one mapping between interface and protocol
  * Thread support: access XCB from multiple threads, with no explicit locking
  * Easy creation of new extensions: automatically generates interface from
    machine-parsable protocol descriptions
Description-md5: 350c71a11fce197bfdd81f2173c8c47b
Multi-Arch: same
Homepage: https://xcb.freedesktop.org
Tag: devel::lang:c, devel::library, implemented-in::c, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxcb/libxcb-render0-dev_1.17.0-2+b1_arm64.deb
Size: 118604
MD5sum: 799c9a0d370479e80bc0efa722420fa7
SHA256: 6b6851e5ab3faea76e00aadba44735b3130c2aeed832048561f504e3f0742255

Package: libxcb-shm0-dev
Source: libxcb (1.17.0-2)
Version: 1.17.0-2+b1
Installed-Size: 154
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxcb-shm0 (= 1.17.0-2+b1), libxcb1-dev
Description-en: X C Binding, shm extension, development files
 This package contains the header and library files needed to build software
 using libxcb-shm, the shm extension for the X C Binding.
 .
 The XCB library provides an interface to the X Window System protocol,
 designed to replace the Xlib interface.  XCB provides several advantages over
 Xlib:
 .
  * Size: small library and lower memory footprint
  * Latency hiding: batch several requests and wait for the replies later
  * Direct protocol access: one-to-one mapping between interface and protocol
  * Thread support: access XCB from multiple threads, with no explicit locking
  * Easy creation of new extensions: automatically generates interface from
    machine-parsable protocol descriptions
Description-md5: 6f179a331f00f73798b8c2cabed1a88f
Multi-Arch: same
Homepage: https://xcb.freedesktop.org
Tag: devel::lang:c, devel::library, implemented-in::c, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxcb/libxcb-shm0-dev_1.17.0-2+b1_arm64.deb
Size: 108140
MD5sum: d41724ffa63b834d3ada1ba8ae69dd57
SHA256: dd6a8c531714063b0f9ec5c231d3dd9d4f7444f9e4ad6124abc56291ee4493d8

Package: libxcb1-dev
Source: libxcb (1.17.0-2)
Version: 1.17.0-2+b1
Installed-Size: 815
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxcb1 (= 1.17.0-2+b1), libxau-dev, libxdmcp-dev
Suggests: libxcb-doc
Description-en: X C Binding, development files
 This package contains the header and library files needed to build software
 using libxcb, the X C Binding.
 .
 The XCB library provides an interface to the X Window System protocol,
 designed to replace the Xlib interface.  XCB provides several advantages over
 Xlib:
 .
  * Size: small library and lower memory footprint
  * Latency hiding: batch several requests and wait for the replies later
  * Direct protocol access: one-to-one mapping between interface and protocol
  * Thread support: access XCB from multiple threads, with no explicit locking
  * Easy creation of new extensions: automatically generates interface from
    machine-parsable protocol descriptions
Description-md5: d028a849d89f18ec7440c6d77483cbe1
Multi-Arch: same
Homepage: https://xcb.freedesktop.org
Tag: devel::lang:c, devel::library, implemented-in::c, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxcb/libxcb1-dev_1.17.0-2+b1_arm64.deb
Size: 181752
MD5sum: 16abd3b62911820593c288169857531a
SHA256: 0a9a765046310884153ccf124c9dde25766274d6ce3edb1cb908a156d9613488

Package: libxext-dev
Source: libxext (2:1.3.4-1)
Version: 2:1.3.4-1+b3
Installed-Size: 342
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxext6 (= 2:1.3.4-1+b3), x11proto-dev, libx11-dev
Suggests: libxext-doc
Description-en: X11 miscellaneous extensions library (development headers)
 libXext provides an X Window System client interface to several extensions to
 the X protocol.
 .
 The supported protocol extensions are:
  - DOUBLE-BUFFER (DBE), the Double Buffer extension;
  - DPMS, the VESA Display Power Management System extension;
  - Extended-Visual-Information (EVI), an extension for gathering extra
    information about the X server's visuals;
  - LBX, the Low Bandwidth X extension;
  - MIT-SHM, the MIT X client/server shared memory extension;
  - MIT-SUNDRY-NONSTANDARD, a miscellaneous extension by MIT;
  - Multi-Buffering, the multi-buffering and stereo display extension;
  - SECURITY, the X security extension;
  - SHAPE, the non-rectangular shaped window extension;
  - SYNC, the X synchronization extension;
  - TOG-CUP, the Open Group's Colormap Utilization extension;
  - XC-APPGROUP, the X Consortium's Application Group extension;
  - XC-MISC, the X Consortium's resource ID querying extension;
  - XTEST, the X test extension (this is one of two client-side
    implementations; the other is in the libXtst library, provided by the
    libxtst6 package);
 .
 libXext also provides a small set of utility functions to aid authors of
 client APIs for X protocol extensions.
 .
 This package contains the development headers for the library found in
 libxext6. Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXext
Description-md5: 9d497aabe7a8734879a278b8413e69c6
Multi-Arch: same
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxext/libxext-dev_1.3.4-1+b3_arm64.deb
Size: 104692
MD5sum: 94610c5758e30a09a36e7b18c1ccec27
SHA256: 8e4334abc63d18cb9074aa4571c8fa4aa43fced729fa9c2137179864bb4dd0f9

Package: libxrender-dev
Source: libxrender
Version: 1:0.9.12-1
Installed-Size: 133
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxrender1 (= 1:0.9.12-1), libx11-dev, x11proto-dev
Description-en: X Rendering Extension client library (development files)
 The X Rendering Extension (Render) introduces digital image composition as
 the foundation of a new rendering model within the X Window System.
 Rendering geometric figures is accomplished by client-side tessellation into
 either triangles or trapezoids.  Text is drawn by loading glyphs into the
 server and rendering sets of them.  The Xrender library exposes this
 extension to X clients.
 .
 This package provides a static library and C header files.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXrender
Description-md5: ab247b71ec2a9c8f09333a5cd3427a89
Multi-Arch: same
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxrender/libxrender-dev_0.9.12-1_arm64.deb
Size: 38780
MD5sum: 52472d7760df1107516a88d1f67a3f90
SHA256: dc1434f847bb727248d6ef219acd814c0b3fe0f846bf7db08320c18e34d09adb

Package: adwaita-icon-theme
Version: 48.1-1
Installed-Size: 13448
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Replaces: adwaita-icon-theme-full (<< 45.1), gnome-themes-standard-data (<< 3.18.0-2~)
Provides: adwaita-icon-theme-full (= 48.1-1), gnome-icon-theme-symbolic
Depends: gtk-update-icon-cache, hicolor-icon-theme
Recommends: librsvg2-common
Suggests: adwaita-icon-theme-legacy
Breaks: adwaita-icon-theme-full (<< 45.1), gnome-themes-standard-data (<< 3.18.0-2~), libmutter-12-0 (<< 44.8-3~), libmutter-13-0 (<< 45.3-3~)
Description-en: default icon theme of GNOME
 This package contains the default icon theme used by the GNOME desktop.
 The icons are used in core apps like Settings, Files, and GNOME Shell.
 .
 Other apps are recommended to include their own icons using the GNOME
 Design Team's Icon Development Kit.
Description-md5: 1e7ddab69a53a6e2e2f8d8b4538bb88f
Multi-Arch: foreign
Homepage: https://gitlab.gnome.org/GNOME/adwaita-icon-theme
Tag: role::data
Section: gnome
Priority: optional
Filename: pool/main/a/adwaita-icon-theme/adwaita-icon-theme_48.1-1_all.deb
Size: 504356
MD5sum: 99fcb1231415cfdf96d17856bfa600a9
SHA256: f60b0577aee314d43d6908ca7f0b8f07dc48e2bb766e7e25035330817e0e827c

Package: hicolor-icon-theme
Version: 0.18-2
Installed-Size: 780
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Description-en: default fallback theme for FreeDesktop.org icon themes
 This is the default fallback theme used by implementations of the
 Freedesktop.org Icon Theme specification.
Description-md5: 653c5f5ecfe0f797f5a047b73a60b6d5
Multi-Arch: foreign
Tag: made-of::icons, made-of::svg, role::app-data, suite::gnome, suite::kde,
 suite::xfce, uitoolkit::gtk, x11::theme
Section: misc
Priority: optional
Filename: pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18-2_all.deb
Size: 11832
MD5sum: adb122bb1773e45d49edf052e71edae9
SHA256: d91fef83a186d3fc9fff293bfd7da4f684f736d15459d258a5a0d251168c1a35

Package: shared-mime-info
Source: shared-mime-info (2.4-5)
Version: 2.4-5+b2
Installed-Size: 5195
Maintainer: Debian freedesktop.org maintainers <pkg-freedesktop-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libgcc-s1 (>= 3.0), libglib2.0-0t64 (>= 2.76.0), libstdc++6 (>= 12), libxml2 (>= 2.7.4)
Description-en: FreeDesktop.org shared MIME database and spec
 This is the shared MIME-info database from the X Desktop Group. It is required
 by any program complying to the Shared MIME-Info Database spec, which is also
 included in this package.
 .
 At this time at least ROX, GNOME, KDE and Xfce use this database.
Description-md5: 6f0051137219a573d6748b4e3bc55889
Multi-Arch: foreign
Homepage: https://freedesktop.org/wiki/Software/shared-mime-info
Tag: admin::configuring, implemented-in::c, interface::graphical,
 interface::x11, role::app-data, role::program, suite::gnome,
 uitoolkit::gtk, works-with::file, x11::application
Section: misc
Priority: optional
Filename: pool/main/s/shared-mime-info/shared-mime-info_2.4-5+b2_arm64.deb
Size: 756268
MD5sum: 460cd921bf615715144741803f3c10ee
SHA256: a68086d0fdffc32fa05b1768f67b83d06344b026a855e29daa7ff02d64deec59

Package: libatk-bridge2.0-0t64
Source: at-spi2-core
Version: 2.56.2-1+deb13u1
Installed-Size: 300
Maintainer: Debian Accessibility Team <pkg-a11y-devel@alioth-lists.debian.net>
Architecture: arm64
Replaces: libatk-bridge2.0-0
Provides: libatk-bridge2.0-0 (= 2.56.2-1+deb13u1)
Depends: libatk1.0-0t64 (= 2.56.2-1+deb13u1), libatspi2.0-0t64 (= 2.56.2-1+deb13u1), libc6 (>= 2.38), libdbus-1-3 (>= 1.10), libglib2.0-0t64 (>= 2.80.0)
Breaks: libatk-bridge2.0-0 (<< 2.56.2-1+deb13u1)
Description-en: AT-SPI 2 toolkit bridge - shared library
 This package contains the ATK bridge shared library.
Description-md5: c290f0f14adb88ba9a3084abd9dc2268
Multi-Arch: same
Homepage: https://wiki.gnome.org/Accessibility
Section: libs
Priority: optional
Filename: pool/main/a/at-spi2-core/libatk-bridge2.0-0t64_2.56.2-1+deb13u1_arm64.deb
Size: 64964
MD5sum: 7052dc9b6c6d685f9fd801333ab65719
SHA256: 78908a4392e2c3ad7dfd696be2881e837aaa4fdc2162c8f257215b2b353fabf7

Package: libatk1.0-0t64
Source: at-spi2-core
Version: 2.56.2-1+deb13u1
Installed-Size: 239
Maintainer: Debian Accessibility Team <pkg-a11y-devel@alioth-lists.debian.net>
Architecture: arm64
Replaces: libatk1.0-0
Provides: libatk1.0-0 (= 2.56.2-1+deb13u1)
Depends: libc6 (>= 2.17), libglib2.0-0t64 (>= 2.80.0), at-spi2-common
Breaks: libatk1.0-0 (<< 2.56.2-1+deb13u1)
Description-en: ATK accessibility toolkit
 ATK is a toolkit providing accessibility interfaces for applications or
 other toolkits. By implementing these interfaces, those other toolkits or
 applications can be used with tools such as screen readers, magnifiers, and
 other alternative input devices.
 .
 This is the runtime part of ATK, needed to run applications built with it.
Description-md5: 1c89fa26cb3e32fd7a97c099285532f8
Multi-Arch: same
Homepage: https://wiki.gnome.org/Accessibility
Section: libs
Priority: optional
Filename: pool/main/a/at-spi2-core/libatk1.0-0t64_2.56.2-1+deb13u1_arm64.deb
Size: 50240
MD5sum: 048f380d287ab030b4a59a2c78cf63d0
SHA256: b8b5039a490c735fc888f6551bfa2f12d69f54af4ed6a9d4a4f7532f81b1500d

Package: libc6
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 23769
Maintainer: GNU Libc Maintainers <debian-glibc@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: glibc
Version: 2.41-12+rpt1+deb13u2
Depends: libgcc-s1
Recommends: libidn2-0 (>= 2.0.5~)
Suggests: glibc-doc, debconf | debconf-2.0, libc-l10n, locales, libnss-nis, libnss-nisplus
Breaks: base-files (<< 13.3~), chrony (<< 4.2-3~), dhcpcd (<< 1:10.1.0-7~), fakechroot (<< 2.19-3.5), firefox (<< 91~), firefox-esr (<< 91~), gnumach-image-1.8-486 (<< 2:1.8+git20210923~), gnumach-image-1.8-486-dbg (<< 2:1.8+git20210923~), gnumach-image-1.8-xen-486 (<< 2:1.8+git20210923~), gnumach-image-1.8-xen-486-dbg (<< 2:1.8+git20210923~), hurd (<< 1:0.9.git20220301-2), libamdhip64-5 (<< 5.7.1-5+b1), libhiprtc-builtins5 (<< 5.7.1-5+b1), librccl1 (<< 5.4.3-3+b1), libswupdate0.1 (<< 2024.12.1+dfsg-1+b3), locales (<< 2.41), locales-all (<< 2.41), lua-swupdate (<< 2024.12.1+dfsg-1+b3), nscd (<< 2.41), pd-scaf (<< 1:0.14.1+darcs20180201-6+b4), postgresql-15-pllua (<< 1:2.0.12-4), postgresql-17-pllua (<< 1:2.0.12-3+b2), python3-iptables (<< 1.0.0-2), python3-mrgingham (<< 1.25-1), python3-onnxruntime (<< 1.20.1+dfsg-2~), sysvinit (<< 3.09-2~), sysvinit-core (<< 3.09-2~), tinydns (<< 1:1.05-14), uwsgi-plugin-pypy3 (<< 0.0.2+b1), valgrind (<< 1:3.19.0-1~)
Conffiles:
 /etc/ld.so.conf.d/aarch64-linux-gnu.conf da8a2db277c6c69cad56b6c778193e40
Description: GNU C Library: Shared libraries
 Contains the standard libraries that are used by nearly all programs on
 the system. This package includes shared versions of the standard C library
 and the standard math library, as well as many others.
Description-md5: 
Homepage: https://www.gnu.org/software/libc/libc.html

Package: libc6
Source: glibc
Version: 2.41-12+deb13u3
Installed-Size: 23769
Maintainer: GNU Libc Maintainers <debian-glibc@lists.debian.org>
Architecture: arm64
Depends: libgcc-s1
Recommends: libidn2-0 (>= 2.0.5~)
Suggests: glibc-doc, debconf | debconf-2.0, libc-l10n, locales, libnss-nis, libnss-nisplus
Breaks: base-files (<< 13.3~), chrony (<< 4.2-3~), dhcpcd (<< 1:10.1.0-7~), fakechroot (<< 2.19-3.5), firefox (<< 91~), firefox-esr (<< 91~), gnumach-image-1.8-486 (<< 2:1.8+git20210923~), gnumach-image-1.8-486-dbg (<< 2:1.8+git20210923~), gnumach-image-1.8-xen-486 (<< 2:1.8+git20210923~), gnumach-image-1.8-xen-486-dbg (<< 2:1.8+git20210923~), hurd (<< 1:0.9.git20220301-2), libamdhip64-5 (<< 5.7.1-5+b1), libhiprtc-builtins5 (<< 5.7.1-5+b1), librccl1 (<< 5.4.3-3+b1), libswupdate0.1 (<< 2024.12.1+dfsg-1+b3), locales (<< 2.41), locales-all (<< 2.41), lua-swupdate (<< 2024.12.1+dfsg-1+b3), nscd (<< 2.41), pd-scaf (<< 1:0.14.1+darcs20180201-6+b4), postgresql-15-pllua (<< 1:2.0.12-4), postgresql-17-pllua (<< 1:2.0.12-3+b2), python3-iptables (<< 1.0.0-2), python3-mrgingham (<< 1.25-1), python3-onnxruntime (<< 1.20.1+dfsg-2~), sysvinit (<< 3.09-2~), sysvinit-core (<< 3.09-2~), tinydns (<< 1:1.05-14), uwsgi-plugin-pypy3 (<< 0.0.2+b1), valgrind (<< 1:3.19.0-1~)
Description-en: GNU C Library: Shared libraries
 Contains the standard libraries that are used by nearly all programs on
 the system. This package includes shared versions of the standard C library
 and the standard math library, as well as many others.
Description-md5: fc3001b0b90a1c8e6690b283a619d57f
Multi-Arch: same
Homepage: https://www.gnu.org/software/libc/libc.html
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/g/glibc/libc6_2.41-12+deb13u3_arm64.deb
Size: 2489480
MD5sum: 8f52fb06f1a025e23bd532569cd42ae3
SHA256: ff529924782d3286181188fc265a6a92e7fe28975fb3a925dc0e05c0ca66e52f

Package: libcairo-gobject2
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 220
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: cairo
Version: 1.18.4-1+rpt1
Depends: libcairo2 (= 1.18.4-1+rpt1), libglib2.0-0t64 (>= 2.68.0)
Description: Cairo 2D vector graphics library (GObject library)
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the GObject library, providing wrapper GObject types
 for all cairo types.
Description-md5: 
Homepage: https://cairographics.org/

Package: libcairo-gobject2
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 221
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libcairo2 (= 1.18.4-1+b1), libglib2.0-0t64 (>= 2.68.0)
Description-en: Cairo 2D vector graphics library (GObject library)
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the GObject library, providing wrapper GObject types
 for all cairo types.
Description-md5: 690c62a0186843ab13a2bea51f0b7609
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/c/cairo/libcairo-gobject2_1.18.4-1+b1_arm64.deb
Size: 130204
MD5sum: 00d6e035deb0b900ee8cd2b9b6d3a9e0
SHA256: 470185fcc3aa8e3fea4e0108bc842ce9179918da44d4d0cf7d67598d3470fd1a

Package: libcairo2
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 1346
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: cairo
Version: 1.18.4-1+rpt1
Depends: libc6 (>= 2.38), libfontconfig1 (>= 2.12.6), libfreetype6 (>= 2.11.1), libpixman-1-0 (>= 0.40.0), libpng16-16t64 (>= 1.6.46), libx11-6, libxcb-render0, libxcb-shm0, libxcb1 (>= 1.6), libxext6, libxrender1, zlib1g (>= 1:1.1.4)
Description: Cairo 2D vector graphics library
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends. Paths consist
 of line segments and cubic splines and can be rendered at any width
 with various join and cap styles. All colors may be specified with
 optional translucence (opacity/alpha) and combined using the
 extended Porter/Duff compositing algebra as found in the X Render
 Extension.
 .
 Cairo exports a stateful rendering API similar in spirit to the path
 construction, text, and painting operators of PostScript, (with the
 significant addition of translucence in the imaging model). When
 complete, the API is intended to support the complete imaging model of
 PDF 1.4.
 .
 This package contains the shared libraries.
Description-md5: 
Homepage: https://cairographics.org/

Package: libcairo2
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 1347
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libfontconfig1 (>= 2.12.6), libfreetype6 (>= 2.11.1), libpixman-1-0 (>= 0.40.0), libpng16-16t64 (>= 1.6.46), libx11-6, libxcb-render0, libxcb-shm0, libxcb1 (>= 1.6), libxext6, libxrender1, zlib1g (>= 1:1.1.4)
Description-en: Cairo 2D vector graphics library
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends. Paths consist
 of line segments and cubic splines and can be rendered at any width
 with various join and cap styles. All colors may be specified with
 optional translucence (opacity/alpha) and combined using the
 extended Porter/Duff compositing algebra as found in the X Render
 Extension.
 .
 Cairo exports a stateful rendering API similar in spirit to the path
 construction, text, and painting operators of PostScript, (with the
 significant addition of translucence in the imaging model). When
 complete, the API is intended to support the complete imaging model of
 PDF 1.4.
 .
 This package contains the shared libraries.
Description-md5: e2ef28df05b26dc2de1ac1f3a201f234
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/c/cairo/libcairo2_1.18.4-1+b1_arm64.deb
Size: 483084
MD5sum: cbdbd886c671fe7577c03cf6c243241b
SHA256: de0e190f4566b51942387fb84fe85f064d23da896b8e2080930d53879a11630d

Package: libcloudproviders0
Source: libcloudproviders
Version: 0.3.6-2
Installed-Size: 152
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libglib2.0-0t64 (>= 2.56.0)
Description-en: cloud provider library
 libcloudproviders is a glib based library that makes it easier to implement
 a cloud provider server or client.
 .
 libcloudproviders also provides a DBus API that allows cloud storage sync
 clients to expose their services. Clients such as file managers and desktop
 environments can then provide integrated access to the cloud providers
 services.
Description-md5: 8674d99a95f8aa7995dee8e8ce395ee8
Multi-Arch: same
Homepage: https://gnome.pages.gitlab.gnome.org/libcloudproviders/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libc/libcloudproviders/libcloudproviders0_0.3.6-2_arm64.deb
Size: 27368
MD5sum: 9275027c09ca4d6f0eb530f14354c698
SHA256: ee5b472cdf4c7d40ef0ff5b120d9d1407ace49dc3fbf61f8a88edf5c802d1466

Package: libcolord2
Source: colord
Version: 1.4.7-3
Installed-Size: 717
Maintainer: Debian freedesktop.org maintainers <pkg-freedesktop-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.29), libglib2.0-0t64 (>= 2.80.0), liblcms2-2 (>= 2.6), libudev1 (>= 196)
Suggests: colord
Description-en: system service to manage device colour profiles -- runtime
 colord is a system service that makes it easy to manage, install and generate
 colour profiles to accurately colour manage input and output devices.
 .
 It provides a D-Bus API for system frameworks to query, a persistent data
 store, and a mechanism for session applications to set system policy.
 .
 This package contains a gobject-based convenience library for programs to
 interact with the colord system daemon.
Description-md5: 4d55f8607f36d5762f983bc2d927fd71
Multi-Arch: same
Homepage: https://www.freedesktop.org/software/colord/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/c/colord/libcolord2_1.4.7-3_arm64.deb
Size: 129596
MD5sum: f718597fcd0789bad6e6eef60db0788b
SHA256: 409ea712ced2cdaed5775ff2179a1f414fb5de79f645c305bbea8f9b40e727dc

Package: libcups2t64
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 764
Maintainer: Debian Printing Team <debian-printing@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: cups
Version: 2.4.10-3+rpt2+deb13u1
Replaces: libcups2
Provides: libcups2 (= 2.4.10-3+rpt2+deb13u1)
Depends: libavahi-client3 (>= 0.6.16), libavahi-common3 (>= 0.6.16), libc6 (>= 2.38), libgnutls30t64 (>= 3.8.1), libgssapi-krb5-2 (>= 1.17), zlib1g (>= 1:1.2.0)
Suggests: cups-common
Breaks: libcups2 (<< 2.4.10-3+rpt2+deb13u1)
Description: Common UNIX Printing System(tm) - Core library
 The Common UNIX Printing System (or CUPS(tm)) is a printing system and
 general replacement for lpd and the like.  It supports the Internet
 Printing Protocol (IPP), and has its own filtering driver model for
 handling various document types.
 .
 This package provides the base shared libraries for CUPS.
Description-md5: 
Homepage: https://github.com/OpenPrinting/cups/

Package: libcups2t64
Source: cups
Version: 2.4.10-3+deb13u2
Installed-Size: 764
Maintainer: Debian Printing Team <debian-printing@lists.debian.org>
Architecture: arm64
Replaces: libcups2
Provides: libcups2 (= 2.4.10-3+deb13u2)
Depends: libavahi-client3 (>= 0.6.16), libavahi-common3 (>= 0.6.16), libc6 (>= 2.38), libgnutls30t64 (>= 3.8.1), libgssapi-krb5-2 (>= 1.17), zlib1g (>= 1:1.2.0)
Suggests: cups-common
Breaks: libcups2 (<< 2.4.10-3+deb13u2)
Description-en: Common UNIX Printing System(tm) - Core library
 The Common UNIX Printing System (or CUPS(tm)) is a printing system and
 general replacement for lpd and the like.  It supports the Internet
 Printing Protocol (IPP), and has its own filtering driver model for
 handling various document types.
 .
 This package provides the base shared libraries for CUPS.
Description-md5: cce9961cb86712146cb19e1b4636f79d
Multi-Arch: same
Homepage: https://github.com/OpenPrinting/cups/
Section: libs
Priority: optional
Filename: pool/main/c/cups/libcups2t64_2.4.10-3+deb13u2_arm64.deb
Size: 235728
MD5sum: 95b6e39e163d1b76d418a88d15a7c941
SHA256: 7ab4a1f78863f9f4c9fab7e56633e84932c94fb835c8f9e83062988be53e5b5d

Package: libcups2t64
Source: cups
Version: 2.4.10-3+deb13u1
Installed-Size: 763
Maintainer: Debian Printing Team <debian-printing@lists.debian.org>
Architecture: arm64
Replaces: libcups2
Provides: libcups2 (= 2.4.10-3+deb13u1)
Depends: libavahi-client3 (>= 0.6.16), libavahi-common3 (>= 0.6.16), libc6 (>= 2.38), libgnutls30t64 (>= 3.8.1), libgssapi-krb5-2 (>= 1.17), zlib1g (>= 1:1.2.0)
Suggests: cups-common
Breaks: libcups2 (<< 2.4.10-3+deb13u1)
Description-en: Common UNIX Printing System(tm) - Core library
 The Common UNIX Printing System (or CUPS(tm)) is a printing system and
 general replacement for lpd and the like.  It supports the Internet
 Printing Protocol (IPP), and has its own filtering driver model for
 handling various document types.
 .
 This package provides the base shared libraries for CUPS.
Description-md5: cce9961cb86712146cb19e1b4636f79d
Homepage: https://github.com/OpenPrinting/cups/
Multi-Arch: same
Section: libs
Priority: optional
Filename: pool/updates/main/c/cups/libcups2t64_2.4.10-3+deb13u1_arm64.deb
Size: 235612
SHA256: db60b136533c89cda258785465f0db2d6e69241cca7fd3117c33e519843bd75e

Package: libepoxy0
Source: libepoxy
Version: 1.5.10-2
Installed-Size: 1519
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.34)
Description-en: OpenGL function pointer management library
 It hides the complexity of dlopen(), dlsym(), glXGetProcAddress(),
 eglGetProcAddress(), etc. from the app developer, with very little
 knowledge needed on their part.  They get to read GL specs and write
 code using undecorated function names like glCompileShader().
Description-md5: 5a791283a61b2b18fba618783b5b7751
Multi-Arch: same
Homepage: https://github.com/anholt/libepoxy
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libe/libepoxy/libepoxy0_1.5.10-2_arm64.deb
Size: 200416
MD5sum: 4cff497a02844784c320bec5cee260a2
SHA256: 905fbc7fb73bd620a10c1c02118bb760d42826a7212bfddadcda9d10d5a23d81

Package: libfontconfig1
Source: fontconfig
Version: 2.15.0-2.3
Installed-Size: 604
Maintainer: Debian freedesktop.org maintainers <pkg-freedesktop-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: libfontconfig
Depends: libc6 (>= 2.38), libexpat1 (>= 2.0.1), libfreetype6 (>= 2.9.1), fontconfig-config (>= 2.15.0-2.3)
Breaks: xpdf (<= 3.03-11)
Description-en: generic font configuration library - runtime
 Fontconfig is a font configuration and customization library, which
 does not depend on the X Window System. It is designed to locate
 fonts within the system and select them according to requirements
 specified by applications.
 .
 This package contains the runtime library needed to launch applications
 using fontconfig.
Description-md5: 79e15bc25852b501452288a133d57a43
Multi-Arch: same
Homepage: https://www.freedesktop.org/wiki/Software/fontconfig/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/f/fontconfig/libfontconfig1_2.15.0-2.3_arm64.deb
Size: 387092
MD5sum: fc0010d61ada9fe7b410b66c74f41eaa
SHA256: 872781cf62926b68c34a4302a3caae334ff8d4d83a2b2477f8fb454460aadc99

Package: libfribidi0
Source: fribidi
Version: 1.0.16-1
Installed-Size: 158
Maintainer: Debian Hebrew Packaging Team <team+hebrew@tracker.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17)
Description-en: Free Implementation of the Unicode BiDi algorithm
 FriBiDi is a BiDi algorithm implementation for Hebrew and/or Arabic
 languages.
 This package contains the shared libraries.
Description-md5: 61cf20beb4c9c8cddf96f40bdc83fbb0
Multi-Arch: same
Homepage: http://www.fribidi.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/f/fribidi/libfribidi0_1.0.16-1_arm64.deb
Size: 26460
MD5sum: 751408d7b244f927f90ac9594fbadc75
SHA256: 5f5bfdf6ef126b0a38f8ebb8751cbbb845fe2cd4e1dd5258d241be243e09897f

Package: libgdk-pixbuf-2.0-0
Source: gdk-pixbuf
Version: 2.42.12+dfsg-4+deb13u1
Installed-Size: 1046
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libgdk-pixbuf2.0-common (>= 2.42.12+dfsg-4+deb13u1), shared-mime-info, libc6 (>= 2.34), libglib2.0-0t64 (>= 2.80.0), libjpeg62-turbo (>= 1.3.1), libpng16-16t64 (>= 1.6.46), libtiff6 (>= 4.0.3)
Description-en: GDK Pixbuf library
 The GDK Pixbuf library provides:
  - Image loading and saving facilities.
  - Fast scaling and compositing of pixbufs.
  - Simple animation loading (ie. animated GIFs)
Description-md5: 63eb319f3f676573afbb3b5585491e65
Homepage: https://www.gtk.org/
Multi-Arch: same
Recommends: libgdk-pixbuf2.0-bin
Section: libs
Priority: optional
Filename: pool/updates/main/g/gdk-pixbuf/libgdk-pixbuf-2.0-0_2.42.12+dfsg-4+deb13u1_arm64.deb
Size: 131480
SHA256: 2090d2ee768d27c3bfad89d34b6915453d3034fa778d4bf15f5144a3fb4a0c78

Package: libglib2.0-0t64
Source: glib2.0
Version: 2.84.4-3~deb13u3
Installed-Size: 4986
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libglib2.0-0 (<< 2.80.0-7~)
Provides: libgio-2.0-0 (= 2.84.4-3~deb13u3), libglib-2.0-0 (= 2.84.4-3~deb13u3), libglib2.0-0 (= 2.84.4-3~deb13u3), libgmodule-2.0-0 (= 2.84.4-3~deb13u3), libgobject-2.0-0 (= 2.84.4-3~deb13u3), libgthread-2.0-0 (= 2.84.4-3~deb13u3)
Depends: libatomic1 (>= 4.8), libc6 (>= 2.38), libffi8 (>= 3.4), libmount1 (>= 2.40~rc2), libpcre2-8-0 (>= 10.22), libselinux1 (>= 3.1~), zlib1g (>= 1:1.2.2)
Recommends: libglib2.0-data, shared-mime-info, xdg-user-dirs
Suggests: low-memory-monitor
Breaks: glib-networking-tests (<< 2.70.0~), gnome-keyring (<< 40.0-3~), gnome-shell (<< 44.9-2~), libedataserver-1.2-26 (<< 3.44.3-2~), libgladeui-2-6 (<< 3.22.2), libglib2.0-0 (<< 2.80.0-7~), libsoup2.4-tests (<< 2.72.0-3~)
Description-en: GLib library of C routines
 GLib is a library containing many useful C routines for things such
 as trees, hashes, lists, and strings.  It is a useful general-purpose
 C library used by projects such as GTK+, GIMP, and GNOME.
 .
 This package contains the shared libraries.
Description-md5: f44de6293be1aa02cd13d73f591580a9
Multi-Arch: same
Homepage: https://gitlab.gnome.org/GNOME/glib
Section: libs
Priority: optional
Filename: pool/main/g/glib2.0/libglib2.0-0t64_2.84.4-3~deb13u3_arm64.deb
Size: 1428404
MD5sum: a8e609b9cc9a83ea0896b89d81020cf9
SHA256: 97d54c95f7e190cc21cc6a94e3e9654c5fac6e7b86db33ca6ff00feae60bced4

Package: libharfbuzz0b
Source: harfbuzz
Version: 10.2.0-1+deb13u1
Installed-Size: 1350
Maintainer: أحمد المحمودي (Ahmed El-Mahmoudy) <aelmahmoudy@users.sourceforge.net>
Architecture: arm64
Replaces: libharfbuzz0, libharfbuzz0a
Depends: libc6 (>= 2.38), libfreetype6 (>= 2.11.1), libglib2.0-0t64 (>= 2.32.0), libgraphite2-3 (>= 1.2.2)
Conflicts: libharfbuzz0, libharfbuzz0a
Description-en: OpenType text shaping engine (shared library)
 HarfBuzz is an implementation of the OpenType Layout engine (aka layout
 engine) and the script-specific logic (aka shaping engine).
 .
 This package contains the shared libraries.
Description-md5: c01a2a5a6349f465ee349884ac4d8667
Multi-Arch: same
Homepage: https://harfbuzz.github.io/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/h/harfbuzz/libharfbuzz0b_10.2.0-1+deb13u1_arm64.deb
Size: 441932
MD5sum: 7398220187b4459a34f2e894c0e75fa6
SHA256: 3ff928f981b54b491ee12e4cf68558cc5d61c652bdab276cd4c4c3fbbcee16ca

Package: libpango-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 558
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: fontconfig (>= 2.15.0), libc6 (>= 2.38), libfribidi0 (>= 1.0.0), libglib2.0-0t64 (>= 2.80.0), libharfbuzz0b (>= 8.4.0), libthai0 (>= 0.1.25)
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpango-1.0-0_1.56.3-1_arm64.deb
Size: 212956
MD5sum: 4d39207955dd04dd2a3a4f28323b142f
SHA256: 5c5c6061afdff84a76418c9c2cf8bd4f3b6174aa7bf39ddf58bfa7702a59d3f2

Package: libpangocairo-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 107
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libcairo2 (>= 1.18.0), libfontconfig1 (>= 2.15.0), libglib2.0-0t64 (>= 2.80.0), libharfbuzz0b (>= 8.4.0), libpango-1.0-0 (= 1.56.3-1), libpangoft2-1.0-0 (= 1.56.3-1)
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpangocairo-1.0-0_1.56.3-1_arm64.deb
Size: 33676
MD5sum: 391f87e685b379e858dcf189a1479bba
SHA256: 1bb68c8dfa0f829cf9834a2dec4af49f82a8dd211e3a9c1fa0446b3f32fa6991

Package: libpangoft2-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 174
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libfontconfig1 (>= 2.15.0), libfreetype6 (>= 2.2.1), libglib2.0-0t64 (>= 2.80.0), libharfbuzz0b (>= 8.4.0), libpango-1.0-0 (= 1.56.3-1)
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpangoft2-1.0-0_1.56.3-1_arm64.deb
Size: 52940
MD5sum: ff5ab37ddb23c21310a3deab28397530
SHA256: f0e32d579c7b40dee0ed43355dd832857cf5d477cfb50b0bda56097eca8a81c0

Package: libwayland-client0
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 150
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.38), libffi8 (>= 3.4)
Description: wayland compositor infrastructure - client library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the client side of
 the Wayland protocol.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-client0
Source: wayland
Version: 1.23.1-3
Installed-Size: 86
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libffi8 (>= 3.4)
Description-en: wayland compositor infrastructure - client library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the client side of
 the Wayland protocol.
Description-md5: 3ba4c2bc4efd026f8d9a8404817c3664
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-client0_1.23.1-3_arm64.deb
Size: 26140
MD5sum: a83235785951590a305e0328220789eb
SHA256: 8abdc649e46470548c545f827e16f52e1bc16d05d4a3794e6dedb2d74ce58c9a

Package: libwayland-cursor0
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 95
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.28), libwayland-client0 (>= 1.20.0)
Description: wayland compositor infrastructure - cursor library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships a helper library to manage cursors.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-cursor0
Source: wayland
Version: 1.23.1-3
Installed-Size: 95
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.28), libwayland-client0 (>= 1.20.0)
Description-en: wayland compositor infrastructure - cursor library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships a helper library to manage cursors.
Description-md5: 5e6c3503f9ce1b6eeb852b17a3957f79
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-cursor0_1.23.1-3_arm64.deb
Size: 11732
MD5sum: 096bd02a8515b7e6efc80a7a87a55a28
SHA256: 824c1ca46458530a670bfd003f1c083e66e395e1800c294a22af38641ccdc11a

Package: libwayland-egl1
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 82
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.17)
Description: wayland compositor infrastructure - EGL library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the Wayland EGL platform
 of the Wayland protocol.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-egl1
Source: wayland
Version: 1.23.1-3
Installed-Size: 82
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17)
Description-en: wayland compositor infrastructure - EGL library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the Wayland EGL platform
 of the Wayland protocol.
Description-md5: 92edd0b217c5e64e02643b5160d26b04
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-egl1_1.23.1-3_arm64.deb
Size: 5952
MD5sum: aa2f20ef6f78948fd7c26d2d23c24b3f
SHA256: fe01fb2f3c5d5b54784563d9826fa505fab61dc30333d71343352bddd3812b18

Package: libx11-6
Source: libx11
Version: 2:1.8.12-1
Installed-Size: 1689
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libxcb1 (>= 1.11.1), libx11-data
Breaks: libx11-xcb1 (<< 2:1.7.0-2)
Description-en: X11 client-side library
 This package provides a client interface to the X Window System, otherwise
 known as 'Xlib'.  It provides a complete API for the basic functions of the
 window system.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 https://gitlab.freedesktop.org/xorg/lib/libX11
Description-md5: 0a0b5a32a2fcdcc685c7f4b7dd731798
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libx11/libx11-6_1.8.12-1_arm64.deb
Size: 794952
MD5sum: 05dc0b6526a8a10bd5c8b64809331dcb
SHA256: 646f2d3f2165c8eebceb7f4aaca31e97a818bb11a045964833a9f764b738bac2

Package: libxcomposite1
Source: libxcomposite
Version: 1:0.4.6-1
Installed-Size: 92
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.4.99.1)
Description-en: X11 Composite extension library
 libXcomposite provides an X Window System client interface to the Composite
 extension to the X protocol.
 .
 The Composite extension allows clients called compositing managers to control
 the final drawing of the screen.  Rendering is done into an off-screen buffer.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXcomposite
Description-md5: 49720e84dd5a26f4429db537758dcedc
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxcomposite/libxcomposite1_0.4.6-1_arm64.deb
Size: 16440
MD5sum: b1558e9440ecb2c716f3de86133dfc0b
SHA256: 0fa60d7733d6354c94cea0b0b8e772a2e317db7040dee4ac84df5d844918a79c

Package: libxcursor1
Source: libxcursor
Version: 1:1.2.3-1
Installed-Size: 101
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libx11-6 (>= 2:1.4.99.1), libxfixes3, libxrender1
Description-en: X cursor management library
 Xcursor is a simple library designed to help locate and load cursors for the
 X Window System.  Cursors can be loaded from files or memory and can exist in
 several sizes; the library automatically picks the best size.  When using
 images loaded from files, Xcursor prefers to use the Render extension's
 CreateCursor request for rendering cursors.  Where the Render extension is
 not supported, Xcursor maps the cursor image to a standard X cursor and uses
 the core X protocol CreateCursor request.
 .
 Preferred themes for cursors can be installed if desired, via
 xcursor-themes or other cursor-theme or icon-theme packages,
 configured with update-alternatives --config x-cursor-theme.
Description-md5: bcab34b890612afb82be0cf91528d573
Multi-Arch: same
Homepage: https://www.x.org
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxcursor/libxcursor1_1.2.3-1_arm64.deb
Size: 39252
MD5sum: b5a751cd4b5df34a54a937a186709601
SHA256: 76d13a27c444f88c44cf50e209e8f9dc5088da330680bd35f6eba0430662a4b5

Package: libxdamage1
Source: libxdamage (1:1.1.6-1)
Version: 1:1.1.6-1+b2
Installed-Size: 91
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.4.99.1)
Description-en: X11 damaged region extension library
 libXdamage provides an X Window System client interface to the DAMAGE
 extension to the X protocol.
 .
 The Damage extension provides for notification of when on-screen regions have
 been 'damaged' (altered).
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXdamage
Description-md5: 98dd17ab9089c578805725bd9bce8f95
Multi-Arch: same
Homepage: https://www.x.org
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxdamage/libxdamage1_1.1.6-1+b2_arm64.deb
Size: 15640
MD5sum: 433a32031eb89963aaead2d8676ebeb7
SHA256: 7803f925e0940b720594f47bab4bc55bea1bdf6f2a3216442c78e53a77f4e19a

Package: libxext6
Source: libxext (2:1.3.4-1)
Version: 2:1.3.4-1+b3
Installed-Size: 181
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0)
Description-en: X11 miscellaneous extension library
 libXext provides an X Window System client interface to several extensions to
 the X protocol.
 .
 The supported protocol extensions are:
  - DOUBLE-BUFFER (DBE), the Double Buffer extension;
  - DPMS, the VESA Display Power Management System extension;
  - Extended-Visual-Information (EVI), an extension for gathering extra
    information about the X server's visuals;
  - LBX, the Low Bandwidth X extension;
  - MIT-SHM, the MIT X client/server shared memory extension;
  - MIT-SUNDRY-NONSTANDARD, a miscellaneous extension by MIT;
  - Multi-Buffering, the multi-buffering and stereo display extension;
  - SECURITY, the X security extension;
  - SHAPE, the non-rectangular shaped window extension;
  - SYNC, the X synchronization extension;
  - TOG-CUP, the Open Group's Colormap Utilization extension;
  - XC-APPGROUP, the X Consortium's Application Group extension;
  - XC-MISC, the X Consortium's resource ID querying extension;
  - XTEST, the X test extension (this is one of two client-side
    implementations; the other is in the libXtst library, provided by the
    libxtst6 package);
 .
 libXext also provides a small set of utility functions to aid authors of
 client APIs for X protocol extensions.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXext
Description-md5: 5c72cf7a13b0990666898813406a2a89
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxext/libxext6_1.3.4-1+b3_arm64.deb
Size: 49244
MD5sum: e40bb47adee49a8617671ce522800f8e
SHA256: 27cf208c6d2924b22ed3b9ceff304b992e1f07ef7b0ef00239585595581dac99

Package: libxfixes3
Source: libxfixes (1:6.0.0-2)
Version: 1:6.0.0-2+b4
Installed-Size: 95
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0)
Description-en: X11 miscellaneous 'fixes' extension library
 libXfixes provides an X Window System client interface to the 'XFIXES'
 extension to the X protocol.
 .
 It provides support for Region types, and some cursor functions.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXfixes
Description-md5: 85c0ed5f6b35005b3aaa0011badce46a
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxfixes/libxfixes3_6.0.0-2+b4_arm64.deb
Size: 20456
MD5sum: 85b1fa718f4c7f915983e8f87dd94a4c
SHA256: d29134cbb9230a50ba1d097743d4d4fcf7826c6b48a2d8a303a0e3fc20b837e6

Package: libxi6
Source: libxi
Version: 2:1.8.2-1
Installed-Size: 135
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0), libxext6
Description-en: X11 Input extension library
 libXi provides an X Window System client interface to the XINPUT
 extension to the X protocol.
 .
 The Input extension allows setup and configuration of multiple input devices,
 and hotplugging of input devices (to be added and removed on the fly).
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXi
Description-md5: d1c377c726e0263738d2666185adc6f3
Multi-Arch: same
Homepage: https://www.x.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxi/libxi6_1.8.2-1_arm64.deb
Size: 77768
MD5sum: aa72d26396073b33da30a70a49717be3
SHA256: b7148d371c908fa81bf45153fdcb3e7d178fe11e15f9907e29ce6e9ed9aaad24

Package: libxinerama1
Source: libxinerama (2:1.1.4-3)
Version: 2:1.1.4-3+b4
Installed-Size: 94
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0), libxext6
Description-en: X11 Xinerama extension library
 libXinerama provides an X Window System client interface to the XINERAMA
 extension to the X protocol.
 .
 The Xinerama (also known as panoramiX) extension allows for multiple screens
 attached to a single display to be treated as belonging together, and to give
 desktop applications a better idea of the monitor layout.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXinerama
Description-md5: 8af4527c5c1d4c9cfadc619f456cc56d
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxinerama/libxinerama1_1.1.4-3+b4_arm64.deb
Size: 16028
MD5sum: 9d925548f7f2875a805df93382555213
SHA256: 780e97f2d0a3f399eeecd616bbadeb5e4417875f271994dc4eaee7bbf9a2239e

Package: libxkbcommon0
Source: libxkbcommon
Version: 1.7.0-2
Installed-Size: 345
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: xkb-data, libc6 (>= 2.38)
Description-en: library interface to the XKB compiler - shared library
 This package provides a library to handle keyboard descriptions, including
 loading them from disk, parsing them and handling their state. It's mainly
 meant for client toolkits, window systems, and other system applications;
 currently that includes Wayland, kmscon, GTK+, Clutter, and more.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 https://github.com/xkbcommon/libxkbcommon.git
Description-md5: 3856681f1fd5bf4962445465a50b2086
Multi-Arch: same
Homepage: https://www.xkbcommon.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxkbcommon/libxkbcommon0_1.7.0-2_arm64.deb
Size: 106024
MD5sum: e3d67a4d84e2520d89f38a557ed1039f
SHA256: 866888d3cfeb32388dd88a2615c4f78ebf8dd7b272821a83494cba260d8fa7d1

Package: libxrandr2
Source: libxrandr (2:1.5.4-1)
Version: 2:1.5.4-1+b3
Installed-Size: 105
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0), libxext6, libxrender1
Description-en: X11 RandR extension library
 libXrandr provides an X Window System client interface to the RandR
 extension to the X protocol.
 .
 The RandR extension allows for run-time configuration of display attributes
 such as resolution, rotation, and reflection.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 https://gitlab.freedesktop.org/xorg/lib/libXrandr
Description-md5: 7952ca205ec4c0af6cd842ebe386b9e9
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxrandr/libxrandr2_1.5.4-1+b3_arm64.deb
Size: 35932
MD5sum: b5d531fe8a3446bbe866c09447f903ce
SHA256: 607a23d6d2cb920e000b24870531a86821cf4e141a4eb0bf38212b47b892d597

Package: libgtk-3-common
Status: install ok installed
Priority: optional
Section: misc
Installed-Size: 30916
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Multi-Arch: foreign
Source: gtk+3.0
Version: 1:3.24.49-3+rpt8
Replaces: libgtk-3-dev (<< 1:3.24.30-3~)
Depends: dconf-gsettings-backend | gsettings-backend
Recommends: libgtk-3-0t64
Breaks: libgtk-3-dev (<< 1:3.24.30-3~)
Conffiles:
 /etc/gtk-3.0/im-multipress.conf c358838e1789c1d4e6da7f525fc922cf
Description: common files for the GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the common files which the libraries need.
Description-md5: 
Homepage: https://www.gtk.org/

Package: libgtk-3-common
Source: gtk+3.0
Version: 3.24.49-3
Installed-Size: 30916
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Replaces: libgtk-3-dev (<< 3.24.30-3~)
Depends: dconf-gsettings-backend | gsettings-backend
Recommends: libgtk-3-0t64
Breaks: libgtk-3-dev (<< 3.24.30-3~)
Description-en: common files for the GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the common files which the libraries need.
Description-md5: 80ace64c76aad30366eb036871cfaf48
Multi-Arch: foreign
Homepage: https://www.gtk.org/
Tag: role::app-data, uitoolkit::gtk, x11::theme
Section: misc
Priority: optional
Filename: pool/main/g/gtk+3.0/libgtk-3-common_3.24.49-3_all.deb
Size: 4908188
MD5sum: d137148698999b9be3864e1301ee9e0c
SHA256: 9161bd6b9933384073ac5bacd6a3bb1e2998877a605411d73041fb0b7fadd605

Package: adwaita-icon-theme
Version: 48.1-1
Installed-Size: 13448
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Replaces: adwaita-icon-theme-full (<< 45.1), gnome-themes-standard-data (<< 3.18.0-2~)
Provides: adwaita-icon-theme-full (= 48.1-1), gnome-icon-theme-symbolic
Depends: gtk-update-icon-cache, hicolor-icon-theme
Recommends: librsvg2-common
Suggests: adwaita-icon-theme-legacy
Breaks: adwaita-icon-theme-full (<< 45.1), gnome-themes-standard-data (<< 3.18.0-2~), libmutter-12-0 (<< 44.8-3~), libmutter-13-0 (<< 45.3-3~)
Description-en: default icon theme of GNOME
 This package contains the default icon theme used by the GNOME desktop.
 The icons are used in core apps like Settings, Files, and GNOME Shell.
 .
 Other apps are recommended to include their own icons using the GNOME
 Design Team's Icon Development Kit.
Description-md5: 1e7ddab69a53a6e2e2f8d8b4538bb88f
Multi-Arch: foreign
Homepage: https://gitlab.gnome.org/GNOME/adwaita-icon-theme
Tag: role::data
Section: gnome
Priority: optional
Filename: pool/main/a/adwaita-icon-theme/adwaita-icon-theme_48.1-1_all.deb
Size: 504356
MD5sum: 99fcb1231415cfdf96d17856bfa600a9
SHA256: f60b0577aee314d43d6908ca7f0b8f07dc48e2bb766e7e25035330817e0e827c

Package: hicolor-icon-theme
Version: 0.18-2
Installed-Size: 780
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Description-en: default fallback theme for FreeDesktop.org icon themes
 This is the default fallback theme used by implementations of the
 Freedesktop.org Icon Theme specification.
Description-md5: 653c5f5ecfe0f797f5a047b73a60b6d5
Multi-Arch: foreign
Tag: made-of::icons, made-of::svg, role::app-data, suite::gnome, suite::kde,
 suite::xfce, uitoolkit::gtk, x11::theme
Section: misc
Priority: optional
Filename: pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18-2_all.deb
Size: 11832
MD5sum: adb122bb1773e45d49edf052e71edae9
SHA256: d91fef83a186d3fc9fff293bfd7da4f684f736d15459d258a5a0d251168c1a35

Package: shared-mime-info
Source: shared-mime-info (2.4-5)
Version: 2.4-5+b2
Installed-Size: 5195
Maintainer: Debian freedesktop.org maintainers <pkg-freedesktop-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libgcc-s1 (>= 3.0), libglib2.0-0t64 (>= 2.76.0), libstdc++6 (>= 12), libxml2 (>= 2.7.4)
Description-en: FreeDesktop.org shared MIME database and spec
 This is the shared MIME-info database from the X Desktop Group. It is required
 by any program complying to the Shared MIME-Info Database spec, which is also
 included in this package.
 .
 At this time at least ROX, GNOME, KDE and Xfce use this database.
Description-md5: 6f0051137219a573d6748b4e3bc55889
Multi-Arch: foreign
Homepage: https://freedesktop.org/wiki/Software/shared-mime-info
Tag: admin::configuring, implemented-in::c, interface::graphical,
 interface::x11, role::app-data, role::program, suite::gnome,
 uitoolkit::gtk, works-with::file, x11::application
Section: misc
Priority: optional
Filename: pool/main/s/shared-mime-info/shared-mime-info_2.4-5+b2_arm64.deb
Size: 756268
MD5sum: 460cd921bf615715144741803f3c10ee
SHA256: a68086d0fdffc32fa05b1768f67b83d06344b026a855e29daa7ff02d64deec59

Package: libatk-bridge2.0-0t64
Source: at-spi2-core
Version: 2.56.2-1+deb13u1
Installed-Size: 300
Maintainer: Debian Accessibility Team <pkg-a11y-devel@alioth-lists.debian.net>
Architecture: arm64
Replaces: libatk-bridge2.0-0
Provides: libatk-bridge2.0-0 (= 2.56.2-1+deb13u1)
Depends: libatk1.0-0t64 (= 2.56.2-1+deb13u1), libatspi2.0-0t64 (= 2.56.2-1+deb13u1), libc6 (>= 2.38), libdbus-1-3 (>= 1.10), libglib2.0-0t64 (>= 2.80.0)
Breaks: libatk-bridge2.0-0 (<< 2.56.2-1+deb13u1)
Description-en: AT-SPI 2 toolkit bridge - shared library
 This package contains the ATK bridge shared library.
Description-md5: c290f0f14adb88ba9a3084abd9dc2268
Multi-Arch: same
Homepage: https://wiki.gnome.org/Accessibility
Section: libs
Priority: optional
Filename: pool/main/a/at-spi2-core/libatk-bridge2.0-0t64_2.56.2-1+deb13u1_arm64.deb
Size: 64964
MD5sum: 7052dc9b6c6d685f9fd801333ab65719
SHA256: 78908a4392e2c3ad7dfd696be2881e837aaa4fdc2162c8f257215b2b353fabf7

Package: libatk1.0-0t64
Source: at-spi2-core
Version: 2.56.2-1+deb13u1
Installed-Size: 239
Maintainer: Debian Accessibility Team <pkg-a11y-devel@alioth-lists.debian.net>
Architecture: arm64
Replaces: libatk1.0-0
Provides: libatk1.0-0 (= 2.56.2-1+deb13u1)
Depends: libc6 (>= 2.17), libglib2.0-0t64 (>= 2.80.0), at-spi2-common
Breaks: libatk1.0-0 (<< 2.56.2-1+deb13u1)
Description-en: ATK accessibility toolkit
 ATK is a toolkit providing accessibility interfaces for applications or
 other toolkits. By implementing these interfaces, those other toolkits or
 applications can be used with tools such as screen readers, magnifiers, and
 other alternative input devices.
 .
 This is the runtime part of ATK, needed to run applications built with it.
Description-md5: 1c89fa26cb3e32fd7a97c099285532f8
Multi-Arch: same
Homepage: https://wiki.gnome.org/Accessibility
Section: libs
Priority: optional
Filename: pool/main/a/at-spi2-core/libatk1.0-0t64_2.56.2-1+deb13u1_arm64.deb
Size: 50240
MD5sum: 048f380d287ab030b4a59a2c78cf63d0
SHA256: b8b5039a490c735fc888f6551bfa2f12d69f54af4ed6a9d4a4f7532f81b1500d

Package: libc6
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 23769
Maintainer: GNU Libc Maintainers <debian-glibc@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: glibc
Version: 2.41-12+rpt1+deb13u2
Depends: libgcc-s1
Recommends: libidn2-0 (>= 2.0.5~)
Suggests: glibc-doc, debconf | debconf-2.0, libc-l10n, locales, libnss-nis, libnss-nisplus
Breaks: base-files (<< 13.3~), chrony (<< 4.2-3~), dhcpcd (<< 1:10.1.0-7~), fakechroot (<< 2.19-3.5), firefox (<< 91~), firefox-esr (<< 91~), gnumach-image-1.8-486 (<< 2:1.8+git20210923~), gnumach-image-1.8-486-dbg (<< 2:1.8+git20210923~), gnumach-image-1.8-xen-486 (<< 2:1.8+git20210923~), gnumach-image-1.8-xen-486-dbg (<< 2:1.8+git20210923~), hurd (<< 1:0.9.git20220301-2), libamdhip64-5 (<< 5.7.1-5+b1), libhiprtc-builtins5 (<< 5.7.1-5+b1), librccl1 (<< 5.4.3-3+b1), libswupdate0.1 (<< 2024.12.1+dfsg-1+b3), locales (<< 2.41), locales-all (<< 2.41), lua-swupdate (<< 2024.12.1+dfsg-1+b3), nscd (<< 2.41), pd-scaf (<< 1:0.14.1+darcs20180201-6+b4), postgresql-15-pllua (<< 1:2.0.12-4), postgresql-17-pllua (<< 1:2.0.12-3+b2), python3-iptables (<< 1.0.0-2), python3-mrgingham (<< 1.25-1), python3-onnxruntime (<< 1.20.1+dfsg-2~), sysvinit (<< 3.09-2~), sysvinit-core (<< 3.09-2~), tinydns (<< 1:1.05-14), uwsgi-plugin-pypy3 (<< 0.0.2+b1), valgrind (<< 1:3.19.0-1~)
Conffiles:
 /etc/ld.so.conf.d/aarch64-linux-gnu.conf da8a2db277c6c69cad56b6c778193e40
Description: GNU C Library: Shared libraries
 Contains the standard libraries that are used by nearly all programs on
 the system. This package includes shared versions of the standard C library
 and the standard math library, as well as many others.
Description-md5: 
Homepage: https://www.gnu.org/software/libc/libc.html

Package: libc6
Source: glibc
Version: 2.41-12+deb13u3
Installed-Size: 23769
Maintainer: GNU Libc Maintainers <debian-glibc@lists.debian.org>
Architecture: arm64
Depends: libgcc-s1
Recommends: libidn2-0 (>= 2.0.5~)
Suggests: glibc-doc, debconf | debconf-2.0, libc-l10n, locales, libnss-nis, libnss-nisplus
Breaks: base-files (<< 13.3~), chrony (<< 4.2-3~), dhcpcd (<< 1:10.1.0-7~), fakechroot (<< 2.19-3.5), firefox (<< 91~), firefox-esr (<< 91~), gnumach-image-1.8-486 (<< 2:1.8+git20210923~), gnumach-image-1.8-486-dbg (<< 2:1.8+git20210923~), gnumach-image-1.8-xen-486 (<< 2:1.8+git20210923~), gnumach-image-1.8-xen-486-dbg (<< 2:1.8+git20210923~), hurd (<< 1:0.9.git20220301-2), libamdhip64-5 (<< 5.7.1-5+b1), libhiprtc-builtins5 (<< 5.7.1-5+b1), librccl1 (<< 5.4.3-3+b1), libswupdate0.1 (<< 2024.12.1+dfsg-1+b3), locales (<< 2.41), locales-all (<< 2.41), lua-swupdate (<< 2024.12.1+dfsg-1+b3), nscd (<< 2.41), pd-scaf (<< 1:0.14.1+darcs20180201-6+b4), postgresql-15-pllua (<< 1:2.0.12-4), postgresql-17-pllua (<< 1:2.0.12-3+b2), python3-iptables (<< 1.0.0-2), python3-mrgingham (<< 1.25-1), python3-onnxruntime (<< 1.20.1+dfsg-2~), sysvinit (<< 3.09-2~), sysvinit-core (<< 3.09-2~), tinydns (<< 1:1.05-14), uwsgi-plugin-pypy3 (<< 0.0.2+b1), valgrind (<< 1:3.19.0-1~)
Description-en: GNU C Library: Shared libraries
 Contains the standard libraries that are used by nearly all programs on
 the system. This package includes shared versions of the standard C library
 and the standard math library, as well as many others.
Description-md5: fc3001b0b90a1c8e6690b283a619d57f
Multi-Arch: same
Homepage: https://www.gnu.org/software/libc/libc.html
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/g/glibc/libc6_2.41-12+deb13u3_arm64.deb
Size: 2489480
MD5sum: 8f52fb06f1a025e23bd532569cd42ae3
SHA256: ff529924782d3286181188fc265a6a92e7fe28975fb3a925dc0e05c0ca66e52f

Package: libcairo-gobject2
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 220
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: cairo
Version: 1.18.4-1+rpt1
Depends: libcairo2 (= 1.18.4-1+rpt1), libglib2.0-0t64 (>= 2.68.0)
Description: Cairo 2D vector graphics library (GObject library)
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the GObject library, providing wrapper GObject types
 for all cairo types.
Description-md5: 
Homepage: https://cairographics.org/

Package: libcairo-gobject2
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 221
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libcairo2 (= 1.18.4-1+b1), libglib2.0-0t64 (>= 2.68.0)
Description-en: Cairo 2D vector graphics library (GObject library)
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the GObject library, providing wrapper GObject types
 for all cairo types.
Description-md5: 690c62a0186843ab13a2bea51f0b7609
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/c/cairo/libcairo-gobject2_1.18.4-1+b1_arm64.deb
Size: 130204
MD5sum: 00d6e035deb0b900ee8cd2b9b6d3a9e0
SHA256: 470185fcc3aa8e3fea4e0108bc842ce9179918da44d4d0cf7d67598d3470fd1a

Package: libcairo2
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 1346
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Multi-Arch: same
Source: cairo
Version: 1.18.4-1+rpt1
Depends: libc6 (>= 2.38), libfontconfig1 (>= 2.12.6), libfreetype6 (>= 2.11.1), libpixman-1-0 (>= 0.40.0), libpng16-16t64 (>= 1.6.46), libx11-6, libxcb-render0, libxcb-shm0, libxcb1 (>= 1.6), libxext6, libxrender1, zlib1g (>= 1:1.1.4)
Description: Cairo 2D vector graphics library
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends. Paths consist
 of line segments and cubic splines and can be rendered at any width
 with various join and cap styles. All colors may be specified with
 optional translucence (opacity/alpha) and combined using the
 extended Porter/Duff compositing algebra as found in the X Render
 Extension.
 .
 Cairo exports a stateful rendering API similar in spirit to the path
 construction, text, and painting operators of PostScript, (with the
 significant addition of translucence in the imaging model). When
 complete, the API is intended to support the complete imaging model of
 PDF 1.4.
 .
 This package contains the shared libraries.
Description-md5: 
Homepage: https://cairographics.org/

Package: libcairo2
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 1347
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libfontconfig1 (>= 2.12.6), libfreetype6 (>= 2.11.1), libpixman-1-0 (>= 0.40.0), libpng16-16t64 (>= 1.6.46), libx11-6, libxcb-render0, libxcb-shm0, libxcb1 (>= 1.6), libxext6, libxrender1, zlib1g (>= 1:1.1.4)
Description-en: Cairo 2D vector graphics library
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends. Paths consist
 of line segments and cubic splines and can be rendered at any width
 with various join and cap styles. All colors may be specified with
 optional translucence (opacity/alpha) and combined using the
 extended Porter/Duff compositing algebra as found in the X Render
 Extension.
 .
 Cairo exports a stateful rendering API similar in spirit to the path
 construction, text, and painting operators of PostScript, (with the
 significant addition of translucence in the imaging model). When
 complete, the API is intended to support the complete imaging model of
 PDF 1.4.
 .
 This package contains the shared libraries.
Description-md5: e2ef28df05b26dc2de1ac1f3a201f234
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/c/cairo/libcairo2_1.18.4-1+b1_arm64.deb
Size: 483084
MD5sum: cbdbd886c671fe7577c03cf6c243241b
SHA256: de0e190f4566b51942387fb84fe85f064d23da896b8e2080930d53879a11630d

Package: libcloudproviders0
Source: libcloudproviders
Version: 0.3.6-2
Installed-Size: 152
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libglib2.0-0t64 (>= 2.56.0)
Description-en: cloud provider library
 libcloudproviders is a glib based library that makes it easier to implement
 a cloud provider server or client.
 .
 libcloudproviders also provides a DBus API that allows cloud storage sync
 clients to expose their services. Clients such as file managers and desktop
 environments can then provide integrated access to the cloud providers
 services.
Description-md5: 8674d99a95f8aa7995dee8e8ce395ee8
Multi-Arch: same
Homepage: https://gnome.pages.gitlab.gnome.org/libcloudproviders/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libc/libcloudproviders/libcloudproviders0_0.3.6-2_arm64.deb
Size: 27368
MD5sum: 9275027c09ca4d6f0eb530f14354c698
SHA256: ee5b472cdf4c7d40ef0ff5b120d9d1407ace49dc3fbf61f8a88edf5c802d1466

Package: libcolord2
Source: colord
Version: 1.4.7-3
Installed-Size: 717
Maintainer: Debian freedesktop.org maintainers <pkg-freedesktop-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.29), libglib2.0-0t64 (>= 2.80.0), liblcms2-2 (>= 2.6), libudev1 (>= 196)
Suggests: colord
Description-en: system service to manage device colour profiles -- runtime
 colord is a system service that makes it easy to manage, install and generate
 colour profiles to accurately colour manage input and output devices.
 .
 It provides a D-Bus API for system frameworks to query, a persistent data
 store, and a mechanism for session applications to set system policy.
 .
 This package contains a gobject-based convenience library for programs to
 interact with the colord system daemon.
Description-md5: 4d55f8607f36d5762f983bc2d927fd71
Multi-Arch: same
Homepage: https://www.freedesktop.org/software/colord/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/c/colord/libcolord2_1.4.7-3_arm64.deb
Size: 129596
MD5sum: f718597fcd0789bad6e6eef60db0788b
SHA256: 409ea712ced2cdaed5775ff2179a1f414fb5de79f645c305bbea8f9b40e727dc

Package: libcups2t64
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 764
Maintainer: Debian Printing Team <debian-printing@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: cups
Version: 2.4.10-3+rpt2+deb13u1
Replaces: libcups2
Provides: libcups2 (= 2.4.10-3+rpt2+deb13u1)
Depends: libavahi-client3 (>= 0.6.16), libavahi-common3 (>= 0.6.16), libc6 (>= 2.38), libgnutls30t64 (>= 3.8.1), libgssapi-krb5-2 (>= 1.17), zlib1g (>= 1:1.2.0)
Suggests: cups-common
Breaks: libcups2 (<< 2.4.10-3+rpt2+deb13u1)
Description: Common UNIX Printing System(tm) - Core library
 The Common UNIX Printing System (or CUPS(tm)) is a printing system and
 general replacement for lpd and the like.  It supports the Internet
 Printing Protocol (IPP), and has its own filtering driver model for
 handling various document types.
 .
 This package provides the base shared libraries for CUPS.
Description-md5: 
Homepage: https://github.com/OpenPrinting/cups/

Package: libcups2t64
Source: cups
Version: 2.4.10-3+deb13u2
Installed-Size: 764
Maintainer: Debian Printing Team <debian-printing@lists.debian.org>
Architecture: arm64
Replaces: libcups2
Provides: libcups2 (= 2.4.10-3+deb13u2)
Depends: libavahi-client3 (>= 0.6.16), libavahi-common3 (>= 0.6.16), libc6 (>= 2.38), libgnutls30t64 (>= 3.8.1), libgssapi-krb5-2 (>= 1.17), zlib1g (>= 1:1.2.0)
Suggests: cups-common
Breaks: libcups2 (<< 2.4.10-3+deb13u2)
Description-en: Common UNIX Printing System(tm) - Core library
 The Common UNIX Printing System (or CUPS(tm)) is a printing system and
 general replacement for lpd and the like.  It supports the Internet
 Printing Protocol (IPP), and has its own filtering driver model for
 handling various document types.
 .
 This package provides the base shared libraries for CUPS.
Description-md5: cce9961cb86712146cb19e1b4636f79d
Multi-Arch: same
Homepage: https://github.com/OpenPrinting/cups/
Section: libs
Priority: optional
Filename: pool/main/c/cups/libcups2t64_2.4.10-3+deb13u2_arm64.deb
Size: 235728
MD5sum: 95b6e39e163d1b76d418a88d15a7c941
SHA256: 7ab4a1f78863f9f4c9fab7e56633e84932c94fb835c8f9e83062988be53e5b5d

Package: libcups2t64
Source: cups
Version: 2.4.10-3+deb13u1
Installed-Size: 763
Maintainer: Debian Printing Team <debian-printing@lists.debian.org>
Architecture: arm64
Replaces: libcups2
Provides: libcups2 (= 2.4.10-3+deb13u1)
Depends: libavahi-client3 (>= 0.6.16), libavahi-common3 (>= 0.6.16), libc6 (>= 2.38), libgnutls30t64 (>= 3.8.1), libgssapi-krb5-2 (>= 1.17), zlib1g (>= 1:1.2.0)
Suggests: cups-common
Breaks: libcups2 (<< 2.4.10-3+deb13u1)
Description-en: Common UNIX Printing System(tm) - Core library
 The Common UNIX Printing System (or CUPS(tm)) is a printing system and
 general replacement for lpd and the like.  It supports the Internet
 Printing Protocol (IPP), and has its own filtering driver model for
 handling various document types.
 .
 This package provides the base shared libraries for CUPS.
Description-md5: cce9961cb86712146cb19e1b4636f79d
Homepage: https://github.com/OpenPrinting/cups/
Multi-Arch: same
Section: libs
Priority: optional
Filename: pool/updates/main/c/cups/libcups2t64_2.4.10-3+deb13u1_arm64.deb
Size: 235612
SHA256: db60b136533c89cda258785465f0db2d6e69241cca7fd3117c33e519843bd75e

Package: libepoxy0
Source: libepoxy
Version: 1.5.10-2
Installed-Size: 1519
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.34)
Description-en: OpenGL function pointer management library
 It hides the complexity of dlopen(), dlsym(), glXGetProcAddress(),
 eglGetProcAddress(), etc. from the app developer, with very little
 knowledge needed on their part.  They get to read GL specs and write
 code using undecorated function names like glCompileShader().
Description-md5: 5a791283a61b2b18fba618783b5b7751
Multi-Arch: same
Homepage: https://github.com/anholt/libepoxy
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libe/libepoxy/libepoxy0_1.5.10-2_arm64.deb
Size: 200416
MD5sum: 4cff497a02844784c320bec5cee260a2
SHA256: 905fbc7fb73bd620a10c1c02118bb760d42826a7212bfddadcda9d10d5a23d81

Package: libfontconfig1
Source: fontconfig
Version: 2.15.0-2.3
Installed-Size: 604
Maintainer: Debian freedesktop.org maintainers <pkg-freedesktop-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: libfontconfig
Depends: libc6 (>= 2.38), libexpat1 (>= 2.0.1), libfreetype6 (>= 2.9.1), fontconfig-config (>= 2.15.0-2.3)
Breaks: xpdf (<= 3.03-11)
Description-en: generic font configuration library - runtime
 Fontconfig is a font configuration and customization library, which
 does not depend on the X Window System. It is designed to locate
 fonts within the system and select them according to requirements
 specified by applications.
 .
 This package contains the runtime library needed to launch applications
 using fontconfig.
Description-md5: 79e15bc25852b501452288a133d57a43
Multi-Arch: same
Homepage: https://www.freedesktop.org/wiki/Software/fontconfig/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/f/fontconfig/libfontconfig1_2.15.0-2.3_arm64.deb
Size: 387092
MD5sum: fc0010d61ada9fe7b410b66c74f41eaa
SHA256: 872781cf62926b68c34a4302a3caae334ff8d4d83a2b2477f8fb454460aadc99

Package: libfribidi0
Source: fribidi
Version: 1.0.16-1
Installed-Size: 158
Maintainer: Debian Hebrew Packaging Team <team+hebrew@tracker.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17)
Description-en: Free Implementation of the Unicode BiDi algorithm
 FriBiDi is a BiDi algorithm implementation for Hebrew and/or Arabic
 languages.
 This package contains the shared libraries.
Description-md5: 61cf20beb4c9c8cddf96f40bdc83fbb0
Multi-Arch: same
Homepage: http://www.fribidi.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/f/fribidi/libfribidi0_1.0.16-1_arm64.deb
Size: 26460
MD5sum: 751408d7b244f927f90ac9594fbadc75
SHA256: 5f5bfdf6ef126b0a38f8ebb8751cbbb845fe2cd4e1dd5258d241be243e09897f

Package: libgdk-pixbuf-2.0-0
Source: gdk-pixbuf
Version: 2.42.12+dfsg-4+deb13u1
Installed-Size: 1046
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libgdk-pixbuf2.0-common (>= 2.42.12+dfsg-4+deb13u1), shared-mime-info, libc6 (>= 2.34), libglib2.0-0t64 (>= 2.80.0), libjpeg62-turbo (>= 1.3.1), libpng16-16t64 (>= 1.6.46), libtiff6 (>= 4.0.3)
Description-en: GDK Pixbuf library
 The GDK Pixbuf library provides:
  - Image loading and saving facilities.
  - Fast scaling and compositing of pixbufs.
  - Simple animation loading (ie. animated GIFs)
Description-md5: 63eb319f3f676573afbb3b5585491e65
Homepage: https://www.gtk.org/
Multi-Arch: same
Recommends: libgdk-pixbuf2.0-bin
Section: libs
Priority: optional
Filename: pool/updates/main/g/gdk-pixbuf/libgdk-pixbuf-2.0-0_2.42.12+dfsg-4+deb13u1_arm64.deb
Size: 131480
SHA256: 2090d2ee768d27c3bfad89d34b6915453d3034fa778d4bf15f5144a3fb4a0c78

Package: libglib2.0-0t64
Source: glib2.0
Version: 2.84.4-3~deb13u3
Installed-Size: 4986
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libglib2.0-0 (<< 2.80.0-7~)
Provides: libgio-2.0-0 (= 2.84.4-3~deb13u3), libglib-2.0-0 (= 2.84.4-3~deb13u3), libglib2.0-0 (= 2.84.4-3~deb13u3), libgmodule-2.0-0 (= 2.84.4-3~deb13u3), libgobject-2.0-0 (= 2.84.4-3~deb13u3), libgthread-2.0-0 (= 2.84.4-3~deb13u3)
Depends: libatomic1 (>= 4.8), libc6 (>= 2.38), libffi8 (>= 3.4), libmount1 (>= 2.40~rc2), libpcre2-8-0 (>= 10.22), libselinux1 (>= 3.1~), zlib1g (>= 1:1.2.2)
Recommends: libglib2.0-data, shared-mime-info, xdg-user-dirs
Suggests: low-memory-monitor
Breaks: glib-networking-tests (<< 2.70.0~), gnome-keyring (<< 40.0-3~), gnome-shell (<< 44.9-2~), libedataserver-1.2-26 (<< 3.44.3-2~), libgladeui-2-6 (<< 3.22.2), libglib2.0-0 (<< 2.80.0-7~), libsoup2.4-tests (<< 2.72.0-3~)
Description-en: GLib library of C routines
 GLib is a library containing many useful C routines for things such
 as trees, hashes, lists, and strings.  It is a useful general-purpose
 C library used by projects such as GTK+, GIMP, and GNOME.
 .
 This package contains the shared libraries.
Description-md5: f44de6293be1aa02cd13d73f591580a9
Multi-Arch: same
Homepage: https://gitlab.gnome.org/GNOME/glib
Section: libs
Priority: optional
Filename: pool/main/g/glib2.0/libglib2.0-0t64_2.84.4-3~deb13u3_arm64.deb
Size: 1428404
MD5sum: a8e609b9cc9a83ea0896b89d81020cf9
SHA256: 97d54c95f7e190cc21cc6a94e3e9654c5fac6e7b86db33ca6ff00feae60bced4

Package: libharfbuzz0b
Source: harfbuzz
Version: 10.2.0-1+deb13u1
Installed-Size: 1350
Maintainer: أحمد المحمودي (Ahmed El-Mahmoudy) <aelmahmoudy@users.sourceforge.net>
Architecture: arm64
Replaces: libharfbuzz0, libharfbuzz0a
Depends: libc6 (>= 2.38), libfreetype6 (>= 2.11.1), libglib2.0-0t64 (>= 2.32.0), libgraphite2-3 (>= 1.2.2)
Conflicts: libharfbuzz0, libharfbuzz0a
Description-en: OpenType text shaping engine (shared library)
 HarfBuzz is an implementation of the OpenType Layout engine (aka layout
 engine) and the script-specific logic (aka shaping engine).
 .
 This package contains the shared libraries.
Description-md5: c01a2a5a6349f465ee349884ac4d8667
Multi-Arch: same
Homepage: https://harfbuzz.github.io/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/h/harfbuzz/libharfbuzz0b_10.2.0-1+deb13u1_arm64.deb
Size: 441932
MD5sum: 7398220187b4459a34f2e894c0e75fa6
SHA256: 3ff928f981b54b491ee12e4cf68558cc5d61c652bdab276cd4c4c3fbbcee16ca

Package: libpango-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 558
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: fontconfig (>= 2.15.0), libc6 (>= 2.38), libfribidi0 (>= 1.0.0), libglib2.0-0t64 (>= 2.80.0), libharfbuzz0b (>= 8.4.0), libthai0 (>= 0.1.25)
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpango-1.0-0_1.56.3-1_arm64.deb
Size: 212956
MD5sum: 4d39207955dd04dd2a3a4f28323b142f
SHA256: 5c5c6061afdff84a76418c9c2cf8bd4f3b6174aa7bf39ddf58bfa7702a59d3f2

Package: libpangocairo-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 107
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libcairo2 (>= 1.18.0), libfontconfig1 (>= 2.15.0), libglib2.0-0t64 (>= 2.80.0), libharfbuzz0b (>= 8.4.0), libpango-1.0-0 (= 1.56.3-1), libpangoft2-1.0-0 (= 1.56.3-1)
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpangocairo-1.0-0_1.56.3-1_arm64.deb
Size: 33676
MD5sum: 391f87e685b379e858dcf189a1479bba
SHA256: 1bb68c8dfa0f829cf9834a2dec4af49f82a8dd211e3a9c1fa0446b3f32fa6991

Package: libpangoft2-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 174
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libfontconfig1 (>= 2.15.0), libfreetype6 (>= 2.2.1), libglib2.0-0t64 (>= 2.80.0), libharfbuzz0b (>= 8.4.0), libpango-1.0-0 (= 1.56.3-1)
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpangoft2-1.0-0_1.56.3-1_arm64.deb
Size: 52940
MD5sum: ff5ab37ddb23c21310a3deab28397530
SHA256: f0e32d579c7b40dee0ed43355dd832857cf5d477cfb50b0bda56097eca8a81c0

Package: libwayland-client0
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 150
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.38), libffi8 (>= 3.4)
Description: wayland compositor infrastructure - client library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the client side of
 the Wayland protocol.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-client0
Source: wayland
Version: 1.23.1-3
Installed-Size: 86
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libffi8 (>= 3.4)
Description-en: wayland compositor infrastructure - client library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the client side of
 the Wayland protocol.
Description-md5: 3ba4c2bc4efd026f8d9a8404817c3664
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-client0_1.23.1-3_arm64.deb
Size: 26140
MD5sum: a83235785951590a305e0328220789eb
SHA256: 8abdc649e46470548c545f827e16f52e1bc16d05d4a3794e6dedb2d74ce58c9a

Package: libwayland-cursor0
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 95
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.28), libwayland-client0 (>= 1.20.0)
Description: wayland compositor infrastructure - cursor library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships a helper library to manage cursors.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-cursor0
Source: wayland
Version: 1.23.1-3
Installed-Size: 95
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.28), libwayland-client0 (>= 1.20.0)
Description-en: wayland compositor infrastructure - cursor library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships a helper library to manage cursors.
Description-md5: 5e6c3503f9ce1b6eeb852b17a3957f79
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-cursor0_1.23.1-3_arm64.deb
Size: 11732
MD5sum: 096bd02a8515b7e6efc80a7a87a55a28
SHA256: 824c1ca46458530a670bfd003f1c083e66e395e1800c294a22af38641ccdc11a

Package: libwayland-egl1
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 82
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.17)
Description: wayland compositor infrastructure - EGL library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the Wayland EGL platform
 of the Wayland protocol.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-egl1
Source: wayland
Version: 1.23.1-3
Installed-Size: 82
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17)
Description-en: wayland compositor infrastructure - EGL library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the Wayland EGL platform
 of the Wayland protocol.
Description-md5: 92edd0b217c5e64e02643b5160d26b04
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-egl1_1.23.1-3_arm64.deb
Size: 5952
MD5sum: aa2f20ef6f78948fd7c26d2d23c24b3f
SHA256: fe01fb2f3c5d5b54784563d9826fa505fab61dc30333d71343352bddd3812b18

Package: libx11-6
Source: libx11
Version: 2:1.8.12-1
Installed-Size: 1689
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libxcb1 (>= 1.11.1), libx11-data
Breaks: libx11-xcb1 (<< 2:1.7.0-2)
Description-en: X11 client-side library
 This package provides a client interface to the X Window System, otherwise
 known as 'Xlib'.  It provides a complete API for the basic functions of the
 window system.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 https://gitlab.freedesktop.org/xorg/lib/libX11
Description-md5: 0a0b5a32a2fcdcc685c7f4b7dd731798
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libx11/libx11-6_1.8.12-1_arm64.deb
Size: 794952
MD5sum: 05dc0b6526a8a10bd5c8b64809331dcb
SHA256: 646f2d3f2165c8eebceb7f4aaca31e97a818bb11a045964833a9f764b738bac2

Package: libxcomposite1
Source: libxcomposite
Version: 1:0.4.6-1
Installed-Size: 92
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.4.99.1)
Description-en: X11 Composite extension library
 libXcomposite provides an X Window System client interface to the Composite
 extension to the X protocol.
 .
 The Composite extension allows clients called compositing managers to control
 the final drawing of the screen.  Rendering is done into an off-screen buffer.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXcomposite
Description-md5: 49720e84dd5a26f4429db537758dcedc
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxcomposite/libxcomposite1_0.4.6-1_arm64.deb
Size: 16440
MD5sum: b1558e9440ecb2c716f3de86133dfc0b
SHA256: 0fa60d7733d6354c94cea0b0b8e772a2e317db7040dee4ac84df5d844918a79c

Package: libxcursor1
Source: libxcursor
Version: 1:1.2.3-1
Installed-Size: 101
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libx11-6 (>= 2:1.4.99.1), libxfixes3, libxrender1
Description-en: X cursor management library
 Xcursor is a simple library designed to help locate and load cursors for the
 X Window System.  Cursors can be loaded from files or memory and can exist in
 several sizes; the library automatically picks the best size.  When using
 images loaded from files, Xcursor prefers to use the Render extension's
 CreateCursor request for rendering cursors.  Where the Render extension is
 not supported, Xcursor maps the cursor image to a standard X cursor and uses
 the core X protocol CreateCursor request.
 .
 Preferred themes for cursors can be installed if desired, via
 xcursor-themes or other cursor-theme or icon-theme packages,
 configured with update-alternatives --config x-cursor-theme.
Description-md5: bcab34b890612afb82be0cf91528d573
Multi-Arch: same
Homepage: https://www.x.org
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxcursor/libxcursor1_1.2.3-1_arm64.deb
Size: 39252
MD5sum: b5a751cd4b5df34a54a937a186709601
SHA256: 76d13a27c444f88c44cf50e209e8f9dc5088da330680bd35f6eba0430662a4b5

Package: libxdamage1
Source: libxdamage (1:1.1.6-1)
Version: 1:1.1.6-1+b2
Installed-Size: 91
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.4.99.1)
Description-en: X11 damaged region extension library
 libXdamage provides an X Window System client interface to the DAMAGE
 extension to the X protocol.
 .
 The Damage extension provides for notification of when on-screen regions have
 been 'damaged' (altered).
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXdamage
Description-md5: 98dd17ab9089c578805725bd9bce8f95
Multi-Arch: same
Homepage: https://www.x.org
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxdamage/libxdamage1_1.1.6-1+b2_arm64.deb
Size: 15640
MD5sum: 433a32031eb89963aaead2d8676ebeb7
SHA256: 7803f925e0940b720594f47bab4bc55bea1bdf6f2a3216442c78e53a77f4e19a

Package: libxext6
Source: libxext (2:1.3.4-1)
Version: 2:1.3.4-1+b3
Installed-Size: 181
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0)
Description-en: X11 miscellaneous extension library
 libXext provides an X Window System client interface to several extensions to
 the X protocol.
 .
 The supported protocol extensions are:
  - DOUBLE-BUFFER (DBE), the Double Buffer extension;
  - DPMS, the VESA Display Power Management System extension;
  - Extended-Visual-Information (EVI), an extension for gathering extra
    information about the X server's visuals;
  - LBX, the Low Bandwidth X extension;
  - MIT-SHM, the MIT X client/server shared memory extension;
  - MIT-SUNDRY-NONSTANDARD, a miscellaneous extension by MIT;
  - Multi-Buffering, the multi-buffering and stereo display extension;
  - SECURITY, the X security extension;
  - SHAPE, the non-rectangular shaped window extension;
  - SYNC, the X synchronization extension;
  - TOG-CUP, the Open Group's Colormap Utilization extension;
  - XC-APPGROUP, the X Consortium's Application Group extension;
  - XC-MISC, the X Consortium's resource ID querying extension;
  - XTEST, the X test extension (this is one of two client-side
    implementations; the other is in the libXtst library, provided by the
    libxtst6 package);
 .
 libXext also provides a small set of utility functions to aid authors of
 client APIs for X protocol extensions.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXext
Description-md5: 5c72cf7a13b0990666898813406a2a89
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxext/libxext6_1.3.4-1+b3_arm64.deb
Size: 49244
MD5sum: e40bb47adee49a8617671ce522800f8e
SHA256: 27cf208c6d2924b22ed3b9ceff304b992e1f07ef7b0ef00239585595581dac99

Package: libxfixes3
Source: libxfixes (1:6.0.0-2)
Version: 1:6.0.0-2+b4
Installed-Size: 95
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0)
Description-en: X11 miscellaneous 'fixes' extension library
 libXfixes provides an X Window System client interface to the 'XFIXES'
 extension to the X protocol.
 .
 It provides support for Region types, and some cursor functions.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXfixes
Description-md5: 85c0ed5f6b35005b3aaa0011badce46a
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxfixes/libxfixes3_6.0.0-2+b4_arm64.deb
Size: 20456
MD5sum: 85b1fa718f4c7f915983e8f87dd94a4c
SHA256: d29134cbb9230a50ba1d097743d4d4fcf7826c6b48a2d8a303a0e3fc20b837e6

Package: libxi6
Source: libxi
Version: 2:1.8.2-1
Installed-Size: 135
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0), libxext6
Description-en: X11 Input extension library
 libXi provides an X Window System client interface to the XINPUT
 extension to the X protocol.
 .
 The Input extension allows setup and configuration of multiple input devices,
 and hotplugging of input devices (to be added and removed on the fly).
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXi
Description-md5: d1c377c726e0263738d2666185adc6f3
Multi-Arch: same
Homepage: https://www.x.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxi/libxi6_1.8.2-1_arm64.deb
Size: 77768
MD5sum: aa72d26396073b33da30a70a49717be3
SHA256: b7148d371c908fa81bf45153fdcb3e7d178fe11e15f9907e29ce6e9ed9aaad24

Package: libxinerama1
Source: libxinerama (2:1.1.4-3)
Version: 2:1.1.4-3+b4
Installed-Size: 94
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0), libxext6
Description-en: X11 Xinerama extension library
 libXinerama provides an X Window System client interface to the XINERAMA
 extension to the X protocol.
 .
 The Xinerama (also known as panoramiX) extension allows for multiple screens
 attached to a single display to be treated as belonging together, and to give
 desktop applications a better idea of the monitor layout.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXinerama
Description-md5: 8af4527c5c1d4c9cfadc619f456cc56d
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxinerama/libxinerama1_1.1.4-3+b4_arm64.deb
Size: 16028
MD5sum: 9d925548f7f2875a805df93382555213
SHA256: 780e97f2d0a3f399eeecd616bbadeb5e4417875f271994dc4eaee7bbf9a2239e

Package: libxkbcommon0
Source: libxkbcommon
Version: 1.7.0-2
Installed-Size: 345
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: xkb-data, libc6 (>= 2.38)
Description-en: library interface to the XKB compiler - shared library
 This package provides a library to handle keyboard descriptions, including
 loading them from disk, parsing them and handling their state. It's mainly
 meant for client toolkits, window systems, and other system applications;
 currently that includes Wayland, kmscon, GTK+, Clutter, and more.
 .
 More information about X.Org can be found at:
 <URL:http://www.X.org>
 .
 This module can be found at
 https://github.com/xkbcommon/libxkbcommon.git
Description-md5: 3856681f1fd5bf4962445465a50b2086
Multi-Arch: same
Homepage: https://www.xkbcommon.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxkbcommon/libxkbcommon0_1.7.0-2_arm64.deb
Size: 106024
MD5sum: e3d67a4d84e2520d89f38a557ed1039f
SHA256: 866888d3cfeb32388dd88a2615c4f78ebf8dd7b272821a83494cba260d8fa7d1

Package: libxrandr2
Source: libxrandr (2:1.5.4-1)
Version: 2:1.5.4-1+b3
Installed-Size: 105
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libx11-6 (>= 2:1.6.0), libxext6, libxrender1
Description-en: X11 RandR extension library
 libXrandr provides an X Window System client interface to the RandR
 extension to the X protocol.
 .
 The RandR extension allows for run-time configuration of display attributes
 such as resolution, rotation, and reflection.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 https://gitlab.freedesktop.org/xorg/lib/libXrandr
Description-md5: 7952ca205ec4c0af6cd842ebe386b9e9
Multi-Arch: same
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/libx/libxrandr/libxrandr2_1.5.4-1+b3_arm64.deb
Size: 35932
MD5sum: b5d531fe8a3446bbe866c09447f903ce
SHA256: 607a23d6d2cb920e000b24870531a86821cf4e141a4eb0bf38212b47b892d597

Package: libgtk-3-common
Status: install ok installed
Priority: optional
Section: misc
Installed-Size: 30916
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Multi-Arch: foreign
Source: gtk+3.0
Version: 1:3.24.49-3+rpt8
Replaces: libgtk-3-dev (<< 1:3.24.30-3~)
Depends: dconf-gsettings-backend | gsettings-backend
Recommends: libgtk-3-0t64
Breaks: libgtk-3-dev (<< 1:3.24.30-3~)
Conffiles:
 /etc/gtk-3.0/im-multipress.conf c358838e1789c1d4e6da7f525fc922cf
Description: common files for the GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the common files which the libraries need.
Description-md5: 
Homepage: https://www.gtk.org/

Package: libgtk-3-common
Source: gtk+3.0
Version: 3.24.49-3
Installed-Size: 30916
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: all
Replaces: libgtk-3-dev (<< 3.24.30-3~)
Depends: dconf-gsettings-backend | gsettings-backend
Recommends: libgtk-3-0t64
Breaks: libgtk-3-dev (<< 3.24.30-3~)
Description-en: common files for the GTK graphical user interface library
 GTK is a multi-platform toolkit for creating graphical user
 interfaces. Offering a complete set of widgets, GTK is suitable
 for projects ranging from small one-off tools to complete application
 suites.
 .
 This package contains the common files which the libraries need.
Description-md5: 80ace64c76aad30366eb036871cfaf48
Multi-Arch: foreign
Homepage: https://www.gtk.org/
Tag: role::app-data, uitoolkit::gtk, x11::theme
Section: misc
Priority: optional
Filename: pool/main/g/gtk+3.0/libgtk-3-common_3.24.49-3_all.deb
Size: 4908188
MD5sum: d137148698999b9be3864e1301ee9e0c
SHA256: 9161bd6b9933384073ac5bacd6a3bb1e2998877a605411d73041fb0b7fadd605

Package: dconf-gsettings-backend
Source: dconf
Version: 0.40.0-5
Installed-Size: 145
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gsettings-backend
Depends: dconf-service (<< 0.40.0-5.1~), dconf-service (>= 0.40.0-5), libdconf1 (= 0.40.0-5), libc6 (>= 2.17), libglib2.0-0t64 (>= 2.80.0)
Description-en: simple configuration storage system - GSettings back-end
 DConf is a low-level key/value database designed for storing desktop
 environment settings.
 .
 This package contains a back-end for GSettings. It is needed by
 applications accessing settings through GSettings to set custom values
 and listen for changes.
Description-md5: 6b19a0652a2cca6e9bf8daa15cc3026b
Multi-Arch: same
Homepage: https://wiki.gnome.org/Projects/dconf
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/d/dconf/dconf-gsettings-backend_0.40.0-5_arm64.deb
Size: 27284
MD5sum: 428d3a0d088e6a7f1ba684c48de80e02
SHA256: 6ba9fcaa892934c9cfc601aeca15cfbac9751cb1377c541b1b0e098ab587a31d

Package: dconf-gsettings-backend
Source: dconf
Version: 0.40.0-5
Installed-Size: 145
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gsettings-backend
Depends: dconf-service (<< 0.40.0-5.1~), dconf-service (>= 0.40.0-5), libdconf1 (= 0.40.0-5), libc6 (>= 2.17), libglib2.0-0t64 (>= 2.80.0)
Description-en: simple configuration storage system - GSettings back-end
 DConf is a low-level key/value database designed for storing desktop
 environment settings.
 .
 This package contains a back-end for GSettings. It is needed by
 applications accessing settings through GSettings to set custom values
 and listen for changes.
Description-md5: 6b19a0652a2cca6e9bf8daa15cc3026b
Multi-Arch: same
Homepage: https://wiki.gnome.org/Projects/dconf
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/d/dconf/dconf-gsettings-backend_0.40.0-5_arm64.deb
Size: 27284
MD5sum: 428d3a0d088e6a7f1ba684c48de80e02
SHA256: 6ba9fcaa892934c9cfc601aeca15cfbac9751cb1377c541b1b0e098ab587a31d

Package: gir1.2-pango-1.0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 136
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: gir1.2-pangocairo-1.0 (= 1.56.3-1), gir1.2-pangofc-1.0 (= 1.56.3-1), gir1.2-pangoft2-1.0 (= 1.56.3-1), gir1.2-pangoot-1.0 (= 1.56.3-1), gir1.2-pangoxft-1.0 (= 1.56.3-1)
Depends: gir1.2-cairo-1.0, gir1.2-fontconfig-2.0, gir1.2-freetype2-2.0, gir1.2-gio-2.0, gir1.2-gobject-2.0, gir1.2-harfbuzz-0.0 (>= 8.4.0), gir1.2-xft-2.0, gir1.2-xlib-2.0, libpango-1.0-0 (= 1.56.3-1), libpangocairo-1.0-0 (= 1.56.3-1), libpangoft2-1.0-0 (= 1.56.3-1), libpangoxft-1.0-0 (= 1.56.3-1)
Description-en: Layout and rendering of internationalized text - gir bindings
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package can be used by other packages using the GIRepository format to
 generate dynamic bindings.
Description-md5: f177c55f2e19760894bc8f51c468361c
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: introspection
Priority: optional
Filename: pool/main/p/pango1.0/gir1.2-pango-1.0_1.56.3-1_arm64.deb
Size: 39092
MD5sum: 7d3f4af7d3cb42e0a0f3fda68ce17b13
SHA256: 3d682289d516906da0b4f0dc8eb8100ebf5ce482b8d02a1e89c4490d6deb5608

Package: libcairo2-dev
Source: cairo (1.18.4-1)
Version: 1.18.4-1+b1
Installed-Size: 235
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Provides: libcairo-dev
Depends: libcairo-gobject2 (= 1.18.4-1+b1), libcairo-script-interpreter2 (= 1.18.4-1+b1), libcairo2 (= 1.18.4-1+b1), libfontconfig-dev, libfreetype-dev (>= 2.13), libglib2.0-dev, libpixman-1-dev, libpng-dev, libsm-dev, libx11-dev, libxcb-render0-dev, libxcb-shm0-dev, libxcb1-dev, libxext-dev, libxrender-dev
Suggests: libcairo2-doc
Description-en: Development files for the Cairo 2D graphics library
 Cairo is a multi-platform library providing anti-aliased
 vector-based rendering for multiple target backends.
 .
 This package contains the development libraries, header files needed by
 programs that want to compile with Cairo.
Description-md5: 07fe86d11452aa2efc887db335b46f58
Multi-Arch: same
Homepage: https://cairographics.org/
Tag: devel::library, role::devel-lib, uitoolkit::gtk
Section: libdevel
Priority: optional
Filename: pool/main/c/cairo/libcairo2-dev_1.18.4-1+b1_arm64.deb
Size: 43392
MD5sum: 1b186c2b0af5b40aa7210029a42ac7b4
SHA256: d20b8c6a96d9c8df192c6c44218466951c5d95f9587af845c699582c94fd79a2

Package: libfontconfig-dev
Source: fontconfig
Version: 2.15.0-2.3
Installed-Size: 872
Maintainer: Debian freedesktop.org maintainers <pkg-freedesktop-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libfontconfig1-dev (<< 2.13.1-3)
Provides: libfontconfig1-dev (= 2.15.0-2.3)
Depends: libfontconfig1 (= 2.15.0-2.3), libexpat1-dev, libfreetype-dev (>= 2.8.1), uuid-dev, pkgconf
Description-en: generic font configuration library - development
 Fontconfig is a font configuration and customization library, which
 does not depend on the X Window System. It is designed to locate
 fonts within the system and select them according to requirements
 specified by applications.
 .
 This package contains the static libraries and headers needed for the
 development of applications using fontconfig.
Description-md5: 050db170deaa19847a8222ec11c75166
Multi-Arch: same
Homepage: https://www.freedesktop.org/wiki/Software/fontconfig/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/f/fontconfig/libfontconfig-dev_2.15.0-2.3_arm64.deb
Size: 411704
MD5sum: dd480346592d43c9081a3749e7611a37
SHA256: 900c6ec77004811e24ca5e014f663e910802ee505c3c29dbd93a8c8325085af8

Package: libfreetype-dev
Source: freetype
Version: 2.13.3+dfsg-1+deb13u1
Installed-Size: 2157
Maintainer: Hugh McMaster <hmc@debian.org>
Architecture: arm64
Replaces: libfreetype6-dev (<< 2.10.1)
Provides: libfreetype6-dev (= 2.13.3+dfsg-1+deb13u1)
Depends: libfreetype6 (= 2.13.3+dfsg-1+deb13u1), libbrotli-dev, libbz2-dev, libc6-dev | libc-dev, libpng-dev, zlib1g-dev | libz-dev
Suggests: freetype2-doc (= 2.13.3+dfsg-1+deb13u1)
Breaks: libfreetype6-dev (<< 2.10.1)
Description-en: FreeType 2 font engine, development files
 The FreeType project is a team of volunteers who develop free,
 portable and high-quality software solutions for digital typography.
 They specifically target embedded systems and focus on providing small,
 efficient and ubiquitous products.
 .
 This package contains all of the supplementary files you need to develop your
 own programs using the FreeType 2 library.
Description-md5: 8875ea8826893bae306fe23dfd81f96f
Homepage: https://freetype.org
Multi-Arch: same
Section: libdevel
Priority: optional
Filename: pool/updates/main/f/freetype/libfreetype-dev_2.13.3+dfsg-1+deb13u1_arm64.deb
Size: 599544
SHA256: 967117e243f1ac18cb822db246ff6c4f482fd272e89ea8b3b7760871ca74b3fe

Package: libfribidi-dev
Source: fribidi
Version: 1.0.16-1
Installed-Size: 291
Maintainer: Debian Hebrew Packaging Team <team+hebrew@tracker.debian.org>
Architecture: arm64
Depends: libfribidi0 (= 1.0.16-1)
Description-en: Development files for FreeBidi library
 FriBiDi is a BiDi algorithm implementation for Hebrew and/or Arabic
 languages.
 This package contains the header files and static libraries for the
 FriBidi C library.
Description-md5: 4dddf6b79d76d215e47387fa37ab5e90
Multi-Arch: same
Homepage: http://www.fribidi.org/
Tag: culture::arabic, culture::hebrew, devel::lang:c, devel::library,
 implemented-in::c, role::devel-lib, role::program, works-with::text,
 works-with::unicode
Section: libdevel
Priority: optional
Filename: pool/main/f/fribidi/libfribidi-dev_1.0.16-1_arm64.deb
Size: 65936
MD5sum: 548089ee67f4d4f75319d1e11d5419ec
SHA256: dd9a71b10f41fb79b54c653bd032fa07f8922547b55eef7fc17d1661da259537

Package: libglib2.0-dev
Source: glib2.0
Version: 2.84.4-3~deb13u3
Installed-Size: 105
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libgio-2.0-dev (<< 2.83), libglib2.0-0-dbg (<< 2.51.4-1~)
Depends: girepository-tools (= 2.84.4-3~deb13u3), libgio-2.0-dev (= 2.84.4-3~deb13u3), libglib2.0-bin (= 2.84.4-3~deb13u3), libglib2.0-dev-bin (= 2.84.4-3~deb13u3)
Suggests: gir1.2-glib-2.0-dev, libglib2.0-doc
Breaks: libgio-2.0-dev (<< 2.83), libglib2.0-0-dbg (<< 2.51.4-1~)
Description-en: Development metapackage for the GLib family of libraries
 GLib is a library containing many useful C routines for things such
 as trees, hashes, lists, and strings.  It is a useful general-purpose
 C library used by projects such as GTK, GIMP, and GNOME.
 .
 This package provides most of the development headers, libraries and
 utilities needed to compile GLib programs, and in most cases is the
 most appropriate package to use as a build-dependency.
 For lower-level packages that are involved in architecture bootstrapping,
 consider switching dependencies to libgio-2.0-dev.
 .
 GObject-Introspection metadata for this library is not included here, and
 can be found in the gir1.2-glib-2.0-dev package.
Description-md5: 7ea731a217a4cf465ca10ffa4d3167ae
Multi-Arch: same
Homepage: https://gitlab.gnome.org/GNOME/glib
Tag: devel::lang:c, devel::library, implemented-in::c, interface::graphical,
 interface::x11, role::devel-lib, role::program, uitoolkit::gtk
Section: libdevel
Priority: optional
Filename: pool/main/g/glib2.0/libglib2.0-dev_2.84.4-3~deb13u3_arm64.deb
Size: 56364
MD5sum: f1773018e68d3d6049118b13a52df311
SHA256: 913883aa6452ddcfff3fd401459e1eb5f66353a0d30e50d16b1d3db87c4d9a1a

Package: libharfbuzz-dev
Source: harfbuzz
Version: 10.2.0-1+deb13u1
Installed-Size: 1775
Maintainer: أحمد المحمودي (Ahmed El-Mahmoudy) <aelmahmoudy@users.sourceforge.net>
Architecture: arm64
Provides: gir1.2-harfbuzz-0.0-dev (= 10.2.0-1+deb13u1)
Depends: gir1.2-freetype2-2.0-dev, gir1.2-gobject-2.0-dev, gir1.2-harfbuzz-0.0 (= 10.2.0-1+deb13u1), libharfbuzz0b (= 10.2.0-1+deb13u1), libharfbuzz-icu0 (= 10.2.0-1+deb13u1), libharfbuzz-gobject0 (= 10.2.0-1+deb13u1), libharfbuzz-subset0 (= 10.2.0-1+deb13u1), libharfbuzz-cairo0 (= 10.2.0-1+deb13u1), libglib2.0-dev, libgraphite2-dev, libicu-dev, libfreetype-dev
Description-en: Development files for OpenType text shaping engine
 HarfBuzz is an implementation of the OpenType Layout engine (aka layout
 engine) and the script-specific logic (aka shaping engine).
 .
 This package contains the header files and static libraries for the
 HarfBuzz library.
Description-md5: 8ebbfe4cc4bcec46b6548326bf0e4b9a
Multi-Arch: same
Homepage: https://harfbuzz.github.io/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/h/harfbuzz/libharfbuzz-dev_10.2.0-1+deb13u1_arm64.deb
Size: 145192
MD5sum: 77243fd1e3b98f6c3ef717a9c30a08e6
SHA256: ca2d8b15e609c72972acdf2cdbf0ebe5391941a07b43cb3994130ebbd52f6a7c

Package: libpango-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 558
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: fontconfig (>= 2.15.0), libc6 (>= 2.38), libfribidi0 (>= 1.0.0), libglib2.0-0t64 (>= 2.80.0), libharfbuzz0b (>= 8.4.0), libthai0 (>= 0.1.25)
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpango-1.0-0_1.56.3-1_arm64.deb
Size: 212956
MD5sum: 4d39207955dd04dd2a3a4f28323b142f
SHA256: 5c5c6061afdff84a76418c9c2cf8bd4f3b6174aa7bf39ddf58bfa7702a59d3f2

Package: libpangocairo-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 107
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libcairo2 (>= 1.18.0), libfontconfig1 (>= 2.15.0), libglib2.0-0t64 (>= 2.80.0), libharfbuzz0b (>= 8.4.0), libpango-1.0-0 (= 1.56.3-1), libpangoft2-1.0-0 (= 1.56.3-1)
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpangocairo-1.0-0_1.56.3-1_arm64.deb
Size: 33676
MD5sum: 391f87e685b379e858dcf189a1479bba
SHA256: 1bb68c8dfa0f829cf9834a2dec4af49f82a8dd211e3a9c1fa0446b3f32fa6991

Package: libpangoft2-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 174
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libfontconfig1 (>= 2.15.0), libfreetype6 (>= 2.2.1), libglib2.0-0t64 (>= 2.80.0), libharfbuzz0b (>= 8.4.0), libpango-1.0-0 (= 1.56.3-1)
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpangoft2-1.0-0_1.56.3-1_arm64.deb
Size: 52940
MD5sum: ff5ab37ddb23c21310a3deab28397530
SHA256: f0e32d579c7b40dee0ed43355dd832857cf5d477cfb50b0bda56097eca8a81c0

Package: libpangoxft-1.0-0
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 106
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17), libfontconfig1 (>= 2.15.0), libglib2.0-0t64 (>= 2.80.0), libpango-1.0-0 (= 1.56.3-1), libpangoft2-1.0-0 (= 1.56.3-1), libx11-6, libxft2 (>> 2.1.1), libxrender1
Description-en: Layout and rendering of internationalized text
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. however, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+-2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends
 .
 This package contains the shared libraries.
Description-md5: e707c4d451a8db4e75f943851824d37d
Multi-Arch: same
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/libpangoxft-1.0-0_1.56.3-1_arm64.deb
Size: 27108
MD5sum: 6abf99a08e05327569863315d9a28fe6
SHA256: 61c62a40d2eb68c21bfd4209cb189d505692f1d3432ccbf526056dca6cce3230

Package: libsysprof-capture-4-dev
Source: sysprof
Version: 48.0-2
Installed-Size: 302
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Replaces: libsysprof-4-dev (<< 3.48.0-3~), sysprof (<< 3.42.1-2~)
Breaks: libsysprof-4-dev (<< 3.48.0-3~), sysprof (<< 3.42.1-2~)
Description-en: capture library for system-wide Linux profiler
 Sysprof is a sampling CPU profiler that uses a ptrace in Linux kernel to
 profile the entire system, not just a single application. Sysprof handles
 shared libraries and applications do not need to be recompiled. In fact they
 don't even have to be restarted.
 .
 This package provides a static library for tools that generate profiling
 capture data. It can be linked into other projects to provide more
 detailed trace information.
Description-md5: 994dfd6270bff19a80ab5fb23a07e437
Multi-Arch: same
Homepage: https://apps.gnome.org/Sysprof/
Section: libdevel
Priority: optional
Filename: pool/main/s/sysprof/libsysprof-capture-4-dev_48.0-2_arm64.deb
Size: 49588
MD5sum: dcb36eb48ccbc8390aabe83a26733f6a
SHA256: 73f30f2a5ff7b378f8d47f1a3e1fcfac74043a4612bf0661c3ea4b96e6e27f98

Package: libthai-dev
Source: libthai (0.1.29-2)
Version: 0.1.29-2+b1
Installed-Size: 139
Maintainer: Theppitak Karoonboonyanan <thep@debian.org>
Architecture: arm64
Depends: libdatrie-dev, pkgconf, libthai0 (= 0.1.29-2+b1)
Suggests: libthai-doc
Enhances: libkhtml5
Description-en: Development files for Thai language support library
 LibThai is a set of Thai language support routines aimed to ease
 developers' tasks to incorporate Thai language support in their applications.
 It includes important Thai-specific functions e.g. word breaking, input and
 output methods as well as basic character and string supports.
 .
 This package contains the development libraries and header files you need to
 develop your programs using the LibThai library.
Description-md5: be71b69519a6b40480d0c4a1bf3861a4
Multi-Arch: same
Homepage: https://linux.thai.net/projects/libthai
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libt/libthai/libthai-dev_0.1.29-2+b1_arm64.deb
Size: 23976
MD5sum: 615e1ff0fadc1588e1dcb7a5504a1558
SHA256: d5452ccc724da0d9d981d9494bbbc6eaa867593344612712d47aafec54311072

Package: libx11-dev
Source: libx11
Version: 2:1.8.12-1
Installed-Size: 2803
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Replaces: x11proto-dev (<< 2019.2)
Depends: libx11-6 (= 2:1.8.12-1), libxau-dev, libxdmcp-dev, x11proto-dev (>= 2019.2-1), xtrans-dev, libxcb1-dev
Suggests: libx11-doc
Description-en: X11 client-side library (development headers)
 This package provides a client interface to the X Window System, otherwise
 known as 'Xlib'.  It provides a complete API for the basic functions of the
 window system.
 .
 This package contains the development headers for the library found in
 libx11-6. Non-developers likely have little use for this package.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 https://gitlab.freedesktop.org/xorg/lib/libX11
Description-md5: f634d43d2be84f3b53cb251c69f05406
Multi-Arch: same
Tag: devel::lang:c, devel::library, implemented-in::c, role::devel-lib,
 x11::library
Section: libdevel
Priority: optional
Filename: pool/main/libx/libx11/libx11-dev_1.8.12-1_arm64.deb
Size: 883116
MD5sum: 20599f2b9acd31a7302333cabf4645e5
SHA256: 147ce590c806ed92d26fa8eaf74f2021043afcb2a828bfc72c4bca2d15df4131

Package: libxft-dev
Source: xft (2.3.6-1)
Version: 2.3.6-1+b4
Installed-Size: 292
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Provides: libxft2-dev
Depends: libxft2 (= 2.3.6-1+b4), libc6-dev | libc-dev, libfontconfig1-dev, libfreetype6-dev, libx11-dev (>= 2:1.0.0), libxrender-dev, zlib1g-dev | libz-dev
Description-en: FreeType-based font drawing library for X (development files)
 Xft provides a client-side font API for X applications, making the FreeType
 font rasterizer available to X clients.  Fontconfig is used for font
 specification resolution.  Where available, the RENDER extension handles
 glyph drawing; otherwise, the core X protocol is used.
 .
 This package provides a static library and C header files.
Description-md5: 361e21531f0392d4741d24575db55848
Multi-Arch: same
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/x/xft/libxft-dev_2.3.6-1+b4_arm64.deb
Size: 71952
MD5sum: b61f8eaee24c4e4966aa90a2d6f647b3
SHA256: ea4aeba79246f684857c7a5771105d7d7b30dd2d1e287edd651ddb958ae54951

Package: libxrender-dev
Source: libxrender
Version: 1:0.9.12-1
Installed-Size: 133
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libxrender1 (= 1:0.9.12-1), libx11-dev, x11proto-dev
Description-en: X Rendering Extension client library (development files)
 The X Rendering Extension (Render) introduces digital image composition as
 the foundation of a new rendering model within the X Window System.
 Rendering geometric figures is accomplished by client-side tessellation into
 either triangles or trapezoids.  Text is drawn by loading glyphs into the
 server and rendering sets of them.  The Xrender library exposes this
 extension to X clients.
 .
 This package provides a static library and C header files.
 .
 More information about X.Org can be found at:
 <URL:https://www.X.org>
 .
 This module can be found at
 git://anongit.freedesktop.org/git/xorg/lib/libXrender
Description-md5: ab247b71ec2a9c8f09333a5cd3427a89
Multi-Arch: same
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libx/libxrender/libxrender-dev_0.9.12-1_arm64.deb
Size: 38780
MD5sum: 52472d7760df1107516a88d1f67a3f90
SHA256: dc1434f847bb727248d6ef219acd814c0b3fe0f846bf7db08320c18e34d09adb

Package: pango1.0-tools
Source: pango1.0
Version: 1.56.3-1
Installed-Size: 242
Maintainer: Debian GNOME Maintainers <pkg-gnome-maintainers@lists.alioth.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libcairo2 (>= 1.18.0), libfontconfig1 (>= 2.15.0), libglib2.0-0t64 (>= 2.80), libharfbuzz0b (>= 8.4.0), libpango-1.0-0 (= 1.56.3-1), libpangocairo-1.0-0 (= 1.56.3-1), libpangoft2-1.0-0 (= 1.56.3-1), libpangoxft-1.0-0 (= 1.56.3-1), libx11-6, libxft2 (>> 2.1.1)
Suggests: graphicsmagick
Description-en: Development utilities for Pango
 Pango is a library for layout and rendering of text, with an emphasis
 on internationalization. Pango can be used anywhere that text layout is
 needed. However, most of the work on Pango-1.0 was done using the GTK+
 widget toolkit as a test platform. Pango forms the core of text and
 font handling for GTK+ 2.0.
 .
 Pango is designed to be modular; the core Pango layout can be used with
 four different font backends:
  - Core X windowing system fonts
  - Client-side fonts on X using the Xft library
  - Direct rendering of scalable fonts using the FreeType library
  - Native fonts on Microsoft backends.
 .
 This package contains pango-view, the Pango text viewer, and pango-list,
 a utility that outputs a list of compatible system fonts.
Description-md5: 936d5dc4980114c255e8591eaf33a5ce
Multi-Arch: foreign
Homepage: https://www.pango.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/p/pango1.0/pango1.0-tools_1.56.3-1_arm64.deb
Size: 42952
MD5sum: f097eaf705fa1945eaed9952f831086e
SHA256: de64a69327d995d2ba5159eb3ae1ca7f779315fb4f82aa3a7c6448d0d414967f

Package: pkgconf
Version: 1.8.1-4
Installed-Size: 65
Maintainer: Andrej Shadura <andrewsh@debian.org>
Architecture: arm64
Replaces: pkg-config (<< 1.8)
Provides: pkg-config (= 1.8.1-4)
Depends: pkgconf-bin (>= 1.8.1-4)
Breaks: pkg-config (<< 1.8)
Description-en: manage compile and link flags for libraries
 pkgconf is an implementation of the pkg-config system, which helps to configure
 compiler and linker flags for development frameworks.
 .
 pkgconf is a replacement for pkg-config, providing additional functionality
 while also maintaining compatibility.
Description-md5: 8cd47ef691944eb5a1949f6c5239e1e8
Multi-Arch: same
Homepage: http://pkgconf.org/
Section: devel
Priority: optional
Filename: pool/main/p/pkgconf/pkgconf_1.8.1-4_arm64.deb
Size: 26148
MD5sum: d448cda6841ad78b73ebdfba9894a08c
SHA256: aaf89947e9a5a6d980d14f43dfde8d0ad4e869b5cd33567321ca8baeb7ee7740

Package: libwayland-client0
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 150
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.38), libffi8 (>= 3.4)
Description: wayland compositor infrastructure - client library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the client side of
 the Wayland protocol.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-client0
Source: wayland
Version: 1.23.1-3
Installed-Size: 86
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libffi8 (>= 3.4)
Description-en: wayland compositor infrastructure - client library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the client side of
 the Wayland protocol.
Description-md5: 3ba4c2bc4efd026f8d9a8404817c3664
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-client0_1.23.1-3_arm64.deb
Size: 26140
MD5sum: a83235785951590a305e0328220789eb
SHA256: 8abdc649e46470548c545f827e16f52e1bc16d05d4a3794e6dedb2d74ce58c9a

Package: libwayland-server0
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 153
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.38), libffi8 (>= 3.4)
Description: wayland compositor infrastructure - server library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the server side of
 the Wayland protocol.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-server0
Source: wayland
Version: 1.23.1-3
Installed-Size: 152
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.38), libffi8 (>= 3.4)
Description-en: wayland compositor infrastructure - server library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the server side of
 the Wayland protocol.
Description-md5: d12a42711d448b23b1fb5d101345af87
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-server0_1.23.1-3_arm64.deb
Size: 33656
MD5sum: af321952ad41c00bdde312b4caeb98c3
SHA256: 062702d57cf07b42ab7f0fa1aac8bc3f605eb47f2f0b9ecb1614674140d79f1b

Package: libwayland-cursor0
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 95
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.28), libwayland-client0 (>= 1.20.0)
Description: wayland compositor infrastructure - cursor library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships a helper library to manage cursors.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-cursor0
Source: wayland
Version: 1.23.1-3
Installed-Size: 95
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.28), libwayland-client0 (>= 1.20.0)
Description-en: wayland compositor infrastructure - cursor library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships a helper library to manage cursors.
Description-md5: 5e6c3503f9ce1b6eeb852b17a3957f79
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-cursor0_1.23.1-3_arm64.deb
Size: 11732
MD5sum: 096bd02a8515b7e6efc80a7a87a55a28
SHA256: 824c1ca46458530a670bfd003f1c083e66e395e1800c294a22af38641ccdc11a

Package: libwayland-egl1
Status: install ok installed
Priority: optional
Section: libs
Installed-Size: 82
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Multi-Arch: same
Source: wayland
Version: 1.24.0-2~bpo13+1~rpt1
Depends: libc6 (>= 2.17)
Description: wayland compositor infrastructure - EGL library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the Wayland EGL platform
 of the Wayland protocol.
Description-md5: 
Homepage: https://wayland.freedesktop.org/

Package: libwayland-egl1
Source: wayland
Version: 1.23.1-3
Installed-Size: 82
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.17)
Description-en: wayland compositor infrastructure - EGL library
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package ships the library that implements the Wayland EGL platform
 of the Wayland protocol.
Description-md5: 92edd0b217c5e64e02643b5160d26b04
Multi-Arch: same
Homepage: https://wayland.freedesktop.org/
Tag: role::shared-lib
Section: libs
Priority: optional
Filename: pool/main/w/wayland/libwayland-egl1_1.23.1-3_arm64.deb
Size: 5952
MD5sum: aa2f20ef6f78948fd7c26d2d23c24b3f
SHA256: fe01fb2f3c5d5b54784563d9826fa505fab61dc30333d71343352bddd3812b18

Package: libwayland-bin
Source: wayland
Version: 1.23.1-3
Installed-Size: 84
Maintainer: Debian X Strike Force <debian-x@lists.debian.org>
Architecture: arm64
Depends: libc6 (>= 2.34), libexpat1 (>= 2.0.1), libxml2 (>= 2.7.4)
Description-en: wayland compositor infrastructure - binary utilities
 Wayland is a protocol for a compositor to talk to its clients as well
 as a C library implementation of that protocol. The compositor can be
 a standalone display server running on Linux kernel modesetting and
 evdev input devices, an X application, or a wayland client
 itself. The clients can be traditional applications, X servers
 (rootless or fullscreen) or other display servers.
 .
 This package contains the development binary utilities
Description-md5: 180d1bbdf852cf1cb78c8a31a5bcd684
Multi-Arch: foreign
Homepage: https://wayland.freedesktop.org/
Tag: devel::lang:c, devel::library, implemented-in::c, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/w/wayland/libwayland-bin_1.23.1-3_arm64.deb
Size: 20804
MD5sum: 22e61b0aeb9cfc0219625274e7e1eef0
SHA256: fefa3c28220df0ea600456fd2300e248391f046c66934f134d17d3208cb8233d

Package: libffi-dev
Source: libffi
Version: 3.4.8-2
Installed-Size: 294
Maintainer: Debian GCC Maintainers <debian-gcc@lists.debian.org>
Architecture: arm64
Depends: libffi8 (= 3.4.8-2)
Conflicts: libffi4-dev
Description-en: Foreign Function Interface library (development files)
 This package contains the headers and static library files necessary for
 building programs which use libffi.
 .
 A foreign function interface is the popular name for the interface that
 allows code written in one language to call code written in another
 language.
Description-md5: cb5b8c2fd242772cae1be91db134642c
Multi-Arch: same
Homepage: https://sourceware.org/libffi/
Tag: devel::library, role::devel-lib
Section: libdevel
Priority: optional
Filename: pool/main/libf/libffi/libffi-dev_3.4.8-2_arm64.deb
Size: 57192
MD5sum: 9faf84424702b5423729deef141d1cb5
SHA256: 55f6d389cc954407cdba6e4ba5e7039dd2042d2ca8929d6f5eb49d6b97ba92de

bash:
  Installed: 5.2.37-2+b9
  Candidate: 5.2.37-2+b9
  Version table:
 *** 5.2.37-2+b9 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
build-essential:
  Installed: 12.12
  Candidate: 12.12
  Version table:
 *** 12.12 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
dnsmasq:
  Installed: 2.91-1+deb13u1
  Candidate: 2.91-1+deb13u1
  Version table:
 *** 2.91-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian-security trixie-security/main armhf Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
network-manager:
  Installed: 1.52.1-1+rpt4
  Candidate: 1.52.1-1+rpt4
  Version table:
 *** 1.52.1-1+rpt4 100
        100 /var/lib/dpkg/status
     1.52.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
g++:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gcc:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
haveged:
  Installed: (none)
  Candidate: 1.9.19-12+deb13u1
  Version table:
     1.9.19-12+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
     1.9.19-12 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
hostapd:
  Installed: (none)
  Candidate: 2:2.10-24
  Version table:
     2:2.10-24 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
iproute2:
  Installed: 6.15.0-1
  Candidate: 6.15.0-1
  Version table:
 *** 6.15.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
iptables:
  Installed: (none)
  Candidate: 1.8.11-2
  Version table:
     1.8.11-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
iw:
  Installed: 6.9-1+b1
  Candidate: 6.9-1+b1
  Version table:
 *** 6.9-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgtk-3-0:
  Installed: (none)
  Candidate: (none)
  Version table:
libgtk-3-dev:
  Installed: (none)
  Candidate: 3.24.49-3
  Version table:
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng-dev:
  Installed: (none)
  Candidate: 1.6.48-1+deb13u5
  Version table:
     1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libqrencode-dev:
  Installed: (none)
  Candidate: 4.1.1-2
  Version table:
     4.1.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
make:
  Installed: 4.4.1-2
  Candidate: 4.4.1-2
  Version table:
 *** 4.4.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
pkg-config:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
procps:
  Installed: 2:4.0.4-9
  Candidate: 2:4.0.4-9
  Version table:
 *** 2:4.0.4-9 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
util-linux:
  Installed: 2.41-5
  Candidate: 2.41-5
  Version table:
 *** 2.41-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-gtk-3.0:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libatk-bridge2.0-dev:
  Installed: (none)
  Candidate: 2.56.2-1+deb13u1
  Version table:
     2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libatk1.0-dev:
  Installed: (none)
  Candidate: 2.56.2-1+deb13u1
  Version table:
     2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2-dev:
  Installed: (none)
  Candidate: 1.18.4-1+b1
  Version table:
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libegl1-mesa-dev:
  Installed: (none)
  Candidate: 25.0.7-2
  Version table:
     25.0.7-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libepoxy-dev:
  Installed: (none)
  Candidate: 1.5.10-2
  Version table:
     1.5.10-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig-dev:
  Installed: (none)
  Candidate: 2.15.0-2.3
  Version table:
     2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfribidi-dev:
  Installed: (none)
  Candidate: 1.0.16-1
  Version table:
     1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgdk-pixbuf-2.0-dev:
  Installed: (none)
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
     2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpango1.0-dev:
  Installed: (none)
  Candidate: 1.56.3-1
  Version table:
     1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-dev:
  Installed: (none)
  Candidate: 1.23.1-3
  Version table:
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcomposite-dev:
  Installed: (none)
  Candidate: 1:0.4.6-1
  Version table:
     1:0.4.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcursor-dev:
  Installed: (none)
  Candidate: 1:1.2.3-1
  Version table:
     1:1.2.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxdamage-dev:
  Installed: (none)
  Candidate: 1:1.1.6-1+b2
  Version table:
     1:1.1.6-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxext-dev:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes-dev:
  Installed: (none)
  Candidate: 1:6.0.0-2+b4
  Version table:
     1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxi-dev:
  Installed: (none)
  Candidate: 2:1.8.2-1
  Version table:
     2:1.8.2-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxinerama-dev:
  Installed: (none)
  Candidate: 2:1.1.4-3+b4
  Version table:
     2:1.1.4-3+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxkbcommon-dev:
  Installed: (none)
  Candidate: 1.7.0-2
  Version table:
     1.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxrandr-dev:
  Installed: (none)
  Candidate: 2:1.5.4-1+b3
  Version table:
     2:1.5.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
wayland-protocols:
  Installed: (none)
  Candidate: 1.44-1
  Version table:
     1.44-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
gir1.2-atk-1.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-cairo-1.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gdkpixbuf-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gio-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-pango-1.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-xlib-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libcloudproviders-dev:
  Installed: (none)
  Candidate: 0.3.6-2
  Version table:
     0.3.6-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgtk-3-common:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
libgtk-3-0t64:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo-gobject2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo-script-interpreter2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig-dev:
  Installed: (none)
  Candidate: 2.15.0-2.3
  Version table:
     2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfreetype-dev:
  Installed: (none)
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
     2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpixman-1-dev:
  Installed: (none)
  Candidate: 0.44.0-3
  Version table:
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng-dev:
  Installed: (none)
  Candidate: 1.6.48-1+deb13u5
  Version table:
     1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libsm-dev:
  Installed: 2:1.2.6-1
  Candidate: 2:1.2.6-1
  Version table:
 *** 2:1.2.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0-dev:
  Installed: (none)
  Candidate: 1.17.0-2+b1
  Version table:
     1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcb-shm0-dev:
  Installed: (none)
  Candidate: 1.17.0-2+b1
  Version table:
     1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcb1-dev:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext-dev:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender-dev:
  Installed: (none)
  Candidate: 1:0.9.12-1
  Version table:
     1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
adwaita-icon-theme:
  Installed: 48.1-1
  Candidate: 48.1-1
  Version table:
 *** 48.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
hicolor-icon-theme:
  Installed: 0.18-2
  Candidate: 0.18-2
  Version table:
 *** 0.18-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
shared-mime-info:
  Installed: 2.4-5+b2
  Candidate: 2.4-5+b2
  Version table:
 *** 2.4-5+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatk-bridge2.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatk1.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo-gobject2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcloudproviders0:
  Installed: 0.3.6-2
  Candidate: 0.3.6-2
  Version table:
 *** 0.3.6-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcolord2:
  Installed: 1.4.7-3
  Candidate: 1.4.7-3
  Version table:
 *** 1.4.7-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcups2t64:
  Installed: 2.4.10-3+rpt2+deb13u1
  Candidate: 2.4.10-3+rpt2+deb13u1
  Version table:
 *** 2.4.10-3+rpt2+deb13u1 100
        100 /var/lib/dpkg/status
     2.4.10-3+deb13u2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
     2.4.10-3+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
libepoxy0:
  Installed: 1.5.10-2
  Candidate: 1.5.10-2
  Version table:
 *** 1.5.10-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfribidi0:
  Installed: 1.0.16-1
  Candidate: 1.0.16-1
  Version table:
 *** 1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgdk-pixbuf-2.0-0:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangocairo-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-cursor0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-egl1:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcomposite1:
  Installed: 1:0.4.6-1
  Candidate: 1:0.4.6-1
  Version table:
 *** 1:0.4.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcursor1:
  Installed: 1:1.2.3-1
  Candidate: 1:1.2.3-1
  Version table:
 *** 1:1.2.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxdamage1:
  Installed: 1:1.1.6-1+b2
  Candidate: 1:1.1.6-1+b2
  Version table:
 *** 1:1.1.6-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes3:
  Installed: 1:6.0.0-2+b4
  Candidate: 1:6.0.0-2+b4
  Version table:
 *** 1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxi6:
  Installed: 2:1.8.2-1
  Candidate: 2:1.8.2-1
  Version table:
 *** 2:1.8.2-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxinerama1:
  Installed: 2:1.1.4-3+b4
  Candidate: 2:1.1.4-3+b4
  Version table:
 *** 2:1.1.4-3+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxkbcommon0:
  Installed: 1.7.0-2
  Candidate: 1.7.0-2
  Version table:
 *** 1.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrandr2:
  Installed: 2:1.5.4-1+b3
  Candidate: 2:1.5.4-1+b3
  Version table:
 *** 2:1.5.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgtk-3-common:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
adwaita-icon-theme:
  Installed: 48.1-1
  Candidate: 48.1-1
  Version table:
 *** 48.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
hicolor-icon-theme:
  Installed: 0.18-2
  Candidate: 0.18-2
  Version table:
 *** 0.18-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
shared-mime-info:
  Installed: 2.4-5+b2
  Candidate: 2.4-5+b2
  Version table:
 *** 2.4-5+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatk-bridge2.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatk1.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo-gobject2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcloudproviders0:
  Installed: 0.3.6-2
  Candidate: 0.3.6-2
  Version table:
 *** 0.3.6-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcolord2:
  Installed: 1.4.7-3
  Candidate: 1.4.7-3
  Version table:
 *** 1.4.7-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcups2t64:
  Installed: 2.4.10-3+rpt2+deb13u1
  Candidate: 2.4.10-3+rpt2+deb13u1
  Version table:
 *** 2.4.10-3+rpt2+deb13u1 100
        100 /var/lib/dpkg/status
     2.4.10-3+deb13u2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
     2.4.10-3+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
libepoxy0:
  Installed: 1.5.10-2
  Candidate: 1.5.10-2
  Version table:
 *** 1.5.10-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfribidi0:
  Installed: 1.0.16-1
  Candidate: 1.0.16-1
  Version table:
 *** 1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgdk-pixbuf-2.0-0:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangocairo-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-cursor0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-egl1:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcomposite1:
  Installed: 1:0.4.6-1
  Candidate: 1:0.4.6-1
  Version table:
 *** 1:0.4.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcursor1:
  Installed: 1:1.2.3-1
  Candidate: 1:1.2.3-1
  Version table:
 *** 1:1.2.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxdamage1:
  Installed: 1:1.1.6-1+b2
  Candidate: 1:1.1.6-1+b2
  Version table:
 *** 1:1.1.6-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes3:
  Installed: 1:6.0.0-2+b4
  Candidate: 1:6.0.0-2+b4
  Version table:
 *** 1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxi6:
  Installed: 2:1.8.2-1
  Candidate: 2:1.8.2-1
  Version table:
 *** 2:1.8.2-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxinerama1:
  Installed: 2:1.1.4-3+b4
  Candidate: 2:1.1.4-3+b4
  Version table:
 *** 2:1.1.4-3+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxkbcommon0:
  Installed: 1.7.0-2
  Candidate: 1.7.0-2
  Version table:
 *** 1.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrandr2:
  Installed: 2:1.5.4-1+b3
  Candidate: 2:1.5.4-1+b3
  Version table:
 *** 2:1.5.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgtk-3-common:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
dconf-gsettings-backend:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gsettings-backend:
  Installed: (none)
  Candidate: (none)
  Version table:
dconf-gsettings-backend:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gsettings-backend:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-pango-1.0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcairo2-dev:
  Installed: (none)
  Candidate: 1.18.4-1+b1
  Version table:
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig-dev:
  Installed: (none)
  Candidate: 2.15.0-2.3
  Version table:
     2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfreetype-dev:
  Installed: (none)
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
     2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfribidi-dev:
  Installed: (none)
  Candidate: 1.0.16-1
  Version table:
     1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libharfbuzz-dev:
  Installed: (none)
  Candidate: 10.2.0-1+deb13u1
  Version table:
     10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangocairo-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoxft-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libsysprof-capture-4-dev:
  Installed: (none)
  Candidate: 48.0-2
  Version table:
     48.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libthai-dev:
  Installed: (none)
  Candidate: 0.1.29-2+b1
  Version table:
     0.1.29-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxft-dev:
  Installed: (none)
  Candidate: 2.3.6-1+b4
  Version table:
     2.3.6-1+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxrender-dev:
  Installed: (none)
  Candidate: 1:0.9.12-1
  Version table:
     1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
pango1.0-tools:
  Installed: (none)
  Candidate: 1.56.3-1
  Version table:
     1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-server0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-cursor0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-egl1:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-bin:
  Installed: (none)
  Candidate: 1.23.1-3
  Version table:
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi-dev:
  Installed: (none)
  Candidate: 3.4.8-2
  Version table:
     3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
base-files:
  Installed: 13.8+deb13u5
  Candidate: 13.8+deb13u5
  Version table:
 *** 13.8+deb13u5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
debianutils:
  Installed: 5.23.2
  Candidate: 5.23.2
  Version table:
 *** 5.23.2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6-dev:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gcc:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
g++:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
make:
  Installed: 4.4.1-2
  Candidate: 4.4.1-2
  Version table:
 *** 4.4.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
dpkg-dev:
  Installed: 1.22.22
  Candidate: 1.22.22
  Version table:
 *** 1.22.22 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
netbase:
  Installed: 6.5
  Candidate: 6.5
  Version table:
 *** 6.5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
dnsmasq-base:
  Installed: 2.91-1+deb13u1
  Candidate: 2.91-1+deb13u1
  Version table:
 *** 2.91-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
runit-helper:
  Installed: 2.16.4
  Candidate: 2.16.4
  Version table:
 *** 2.16.4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libaudit1:
  Installed: 1:4.0.2-2+b2
  Candidate: 1:4.0.2-2+b2
  Version table:
 *** 1:4.0.2-2+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libbluetooth3:
  Installed: 5.82-1.1+rpt1
  Candidate: 5.82-1.1+rpt1
  Version table:
 *** 5.82-1.1+rpt1 100
        100 /var/lib/dpkg/status
     5.82-1.1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcurl3t64-gnutls:
  Installed: 8.14.1-2+deb13u3
  Candidate: 8.14.1-2+deb13u3
  Version table:
 *** 8.14.1-2+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgnutls30t64:
  Installed: 3.8.9-3+deb13u4
  Candidate: 3.8.9-3+deb13u4
  Version table:
 *** 3.8.9-3+deb13u4 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     3.8.9-3+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libjansson4:
  Installed: 2.14-2+b3
  Candidate: 2.14-2+b3
  Version table:
 *** 2.14-2+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libmm-glib0:
  Installed: 1.24.0-1+deb13u1
  Candidate: 1.24.0-1+deb13u1
  Version table:
 *** 1.24.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libndp0:
  Installed: 1.9-1+b1
  Candidate: 1.9-1+b1
  Version table:
 *** 1.9-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnetplan1:
  Installed: 1.1.2-7+rpt1
  Candidate: 1.1.2-7+rpt1
  Version table:
 *** 1.1.2-7+rpt1 100
        100 /var/lib/dpkg/status
     1.1.2-7 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libnewt0.52:
  Installed: 0.52.25-1
  Candidate: 0.52.25-1
  Version table:
 *** 0.52.25-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnm0:
  Installed: 1.52.1-1+rpt4
  Candidate: 1.52.1-1+rpt4
  Version table:
 *** 1.52.1-1+rpt4 100
        100 /var/lib/dpkg/status
     1.52.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpsl5t64:
  Installed: 0.21.2-1.1+b1
  Candidate: 0.21.2-1.1+b1
  Version table:
 *** 0.21.2-1.1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libreadline8t64:
  Installed: 8.2-6
  Candidate: 8.2-6
  Version table:
 *** 8.2-6 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libselinux1:
  Installed: 3.8.1-1
  Candidate: 3.8.1-1
  Version table:
 *** 3.8.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libsystemd0:
  Installed: 257.13-1~deb13u1
  Candidate: 257.13-1~deb13u1
  Version table:
 *** 257.13-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     257.8-1~deb13u2 500
        500 http://deb.debian.org/debian trixie-updates/main arm64 Packages
libteamdctl0:
  Installed: 1.31-1+b2
  Candidate: 1.31-1+b2
  Version table:
 *** 1.31-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libudev1:
  Installed: 257.13-1~deb13u1
  Candidate: 257.13-1~deb13u1
  Version table:
 *** 257.13-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     257.8-1~deb13u2 500
        500 http://deb.debian.org/debian trixie-updates/main arm64 Packages
netplan.io:
  Installed: 1.1.2-7+rpt1
  Candidate: 1.1.2-7+rpt1
  Version table:
 *** 1.1.2-7+rpt1 100
        100 /var/lib/dpkg/status
     1.1.2-7 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
default-dbus-system-bus:
  Installed: (none)
  Candidate: (none)
  Version table:
dbus-system-bus:
  Installed: (none)
  Candidate: (none)
  Version table:
adduser:
  Installed: 3.152
  Candidate: 3.152
  Version table:
 *** 3.152 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libaudit1:
  Installed: 1:4.0.2-2+b2
  Candidate: 1:4.0.2-2+b2
  Version table:
 *** 1:4.0.2-2+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libbluetooth3:
  Installed: 5.82-1.1+rpt1
  Candidate: 5.82-1.1+rpt1
  Version table:
 *** 5.82-1.1+rpt1 100
        100 /var/lib/dpkg/status
     5.82-1.1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcurl3t64-gnutls:
  Installed: 8.14.1-2+deb13u3
  Candidate: 8.14.1-2+deb13u3
  Version table:
 *** 8.14.1-2+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgnutls30t64:
  Installed: 3.8.9-3+deb13u4
  Candidate: 3.8.9-3+deb13u4
  Version table:
 *** 3.8.9-3+deb13u4 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     3.8.9-3+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libjansson4:
  Installed: 2.14-2+b3
  Candidate: 2.14-2+b3
  Version table:
 *** 2.14-2+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libmm-glib0:
  Installed: 1.24.0-1+deb13u1
  Candidate: 1.24.0-1+deb13u1
  Version table:
 *** 1.24.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libndp0:
  Installed: 1.9-1+b1
  Candidate: 1.9-1+b1
  Version table:
 *** 1.9-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnewt0.52:
  Installed: 0.52.25-1
  Candidate: 0.52.25-1
  Version table:
 *** 0.52.25-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnm0:
  Installed: 1.52.1-1+rpt4
  Candidate: 1.52.1-1+rpt4
  Version table:
 *** 1.52.1-1+rpt4 100
        100 /var/lib/dpkg/status
     1.52.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpsl5t64:
  Installed: 0.21.2-1.1+b1
  Candidate: 0.21.2-1.1+b1
  Version table:
 *** 0.21.2-1.1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libreadline8t64:
  Installed: 8.2-6
  Candidate: 8.2-6
  Version table:
 *** 8.2-6 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libselinux1:
  Installed: 3.8.1-1
  Candidate: 3.8.1-1
  Version table:
 *** 3.8.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libsystemd0:
  Installed: 257.13-1~deb13u1
  Candidate: 257.13-1~deb13u1
  Version table:
 *** 257.13-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     257.8-1~deb13u2 500
        500 http://deb.debian.org/debian trixie-updates/main arm64 Packages
libteamdctl0:
  Installed: 1.31-1+b2
  Candidate: 1.31-1+b2
  Version table:
 *** 1.31-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libudev1:
  Installed: 257.13-1~deb13u1
  Candidate: 257.13-1~deb13u1
  Version table:
 *** 257.13-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     257.8-1~deb13u2 500
        500 http://deb.debian.org/debian trixie-updates/main arm64 Packages
default-dbus-system-bus:
  Installed: (none)
  Candidate: (none)
  Version table:
dbus-system-bus:
  Installed: (none)
  Candidate: (none)
  Version table:
adduser:
  Installed: 3.152
  Candidate: 3.152
  Version table:
 *** 3.152 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
cpp:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
cpp-aarch64-linux-gnu:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gcc:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
g++-14:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
g++-aarch64-linux-gnu:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gcc-14:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
cpp:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
cpp-aarch64-linux-gnu:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gcc-14:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gcc-aarch64-linux-gnu:
  Installed: 4:14.2.0-1
  Candidate: 4:14.2.0-1
  Version table:
 *** 4:14.2.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libhavege2:
  Installed: (none)
  Candidate: 1.9.19-12+deb13u1
  Version table:
     1.9.19-12+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
     1.9.19-12 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libhavege2:
  Installed: (none)
  Candidate: 1.9.19-12+deb13u1
  Version table:
     1.9.19-12+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
     1.9.19-12 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libnl-3-200:
  Installed: 3.7.0-2
  Candidate: 3.7.0-2
  Version table:
 *** 3.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnl-genl-3-200:
  Installed: 3.7.0-2
  Candidate: 3.7.0-2
  Version table:
 *** 3.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnl-route-3-200:
  Installed: 3.7.0-2
  Candidate: 3.7.0-2
  Version table:
 *** 3.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libssl3t64:
  Installed: 3.5.6-1~deb13u1
  Candidate: 3.5.6-1~deb13u1
  Version table:
 *** 3.5.6-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     3.5.5-1~deb13u2 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
debconf:
  Installed: 1.5.91
  Candidate: 1.5.91
  Version table:
 *** 1.5.91 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
debconf-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
libbpf1:
  Installed: 1:1.5.0-3
  Candidate: 1:1.5.0-3
  Version table:
 *** 1:1.5.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcap2:
  Installed: 1:2.75-10+deb13u1+b1
  Candidate: 1:2.75-10+deb13u1+b1
  Version table:
 *** 1:2.75-10+deb13u1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libdb5.3t64:
  Installed: 5.3.28+dfsg2-9
  Candidate: 5.3.28+dfsg2-9
  Version table:
 *** 5.3.28+dfsg2-9 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libelf1t64:
  Installed: 0.192-4
  Candidate: 0.192-4
  Version table:
 *** 0.192-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libmnl0:
  Installed: 1.0.5-3
  Candidate: 1.0.5-3
  Version table:
 *** 1.0.5-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libselinux1:
  Installed: 3.8.1-1
  Candidate: 3.8.1-1
  Version table:
 *** 3.8.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libtirpc3t64:
  Installed: 1.3.6+ds-1
  Candidate: 1.3.6+ds-1
  Version table:
 *** 1.3.6+ds-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxtables12:
  Installed: 1.8.11-2
  Candidate: 1.8.11-2
  Version table:
 *** 1.8.11-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcap2-bin:
  Installed: 1:2.75-10+deb13u1+b1
  Candidate: 1:2.75-10+deb13u1+b1
  Version table:
 *** 1:2.75-10+deb13u1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libip4tc2:
  Installed: (none)
  Candidate: 1.8.11-2
  Version table:
     1.8.11-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libip6tc2:
  Installed: (none)
  Candidate: 1.8.11-2
  Version table:
     1.8.11-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxtables12:
  Installed: 1.8.11-2
  Candidate: 1.8.11-2
  Version table:
 *** 1.8.11-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
netbase:
  Installed: 6.5
  Candidate: 6.5
  Version table:
 *** 6.5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libmnl0:
  Installed: 1.0.5-3
  Candidate: 1.0.5-3
  Version table:
 *** 1.0.5-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnetfilter-conntrack3:
  Installed: 1.1.0-1
  Candidate: 1.1.0-1
  Version table:
 *** 1.1.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnfnetlink0:
  Installed: 1.0.2-3
  Candidate: 1.0.2-3
  Version table:
 *** 1.0.2-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnftnl11:
  Installed: 1.2.9-1
  Candidate: 1.2.9-1
  Version table:
 *** 1.2.9-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libnl-3-200:
  Installed: 3.7.0-2
  Candidate: 3.7.0-2
  Version table:
 *** 3.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libnl-genl-3-200:
  Installed: 3.7.0-2
  Candidate: 3.7.0-2
  Version table:
 *** 3.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-gtk-3.0:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libatk-bridge2.0-dev:
  Installed: (none)
  Candidate: 2.56.2-1+deb13u1
  Version table:
     2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libatk1.0-dev:
  Installed: (none)
  Candidate: 2.56.2-1+deb13u1
  Version table:
     2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2-dev:
  Installed: (none)
  Candidate: 1.18.4-1+b1
  Version table:
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libegl1-mesa-dev:
  Installed: (none)
  Candidate: 25.0.7-2
  Version table:
     25.0.7-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libepoxy-dev:
  Installed: (none)
  Candidate: 1.5.10-2
  Version table:
     1.5.10-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig-dev:
  Installed: (none)
  Candidate: 2.15.0-2.3
  Version table:
     2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfribidi-dev:
  Installed: (none)
  Candidate: 1.0.16-1
  Version table:
     1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgdk-pixbuf-2.0-dev:
  Installed: (none)
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
     2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpango1.0-dev:
  Installed: (none)
  Candidate: 1.56.3-1
  Version table:
     1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-dev:
  Installed: (none)
  Candidate: 1.23.1-3
  Version table:
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcomposite-dev:
  Installed: (none)
  Candidate: 1:0.4.6-1
  Version table:
     1:0.4.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcursor-dev:
  Installed: (none)
  Candidate: 1:1.2.3-1
  Version table:
     1:1.2.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxdamage-dev:
  Installed: (none)
  Candidate: 1:1.1.6-1+b2
  Version table:
     1:1.1.6-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxext-dev:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes-dev:
  Installed: (none)
  Candidate: 1:6.0.0-2+b4
  Version table:
     1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxi-dev:
  Installed: (none)
  Candidate: 2:1.8.2-1
  Version table:
     2:1.8.2-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxinerama-dev:
  Installed: (none)
  Candidate: 2:1.1.4-3+b4
  Version table:
     2:1.1.4-3+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxkbcommon-dev:
  Installed: (none)
  Candidate: 1.7.0-2
  Version table:
     1.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxrandr-dev:
  Installed: (none)
  Candidate: 2:1.5.4-1+b3
  Version table:
     2:1.5.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
wayland-protocols:
  Installed: (none)
  Candidate: 1.44-1
  Version table:
     1.44-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
gir1.2-atk-1.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-cairo-1.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gdkpixbuf-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gio-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-pango-1.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-xlib-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libcloudproviders-dev:
  Installed: (none)
  Candidate: 0.3.6-2
  Version table:
     0.3.6-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgtk-3-common:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
libgtk-3-0t64:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g-dev:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libqrencode4:
  Installed: 4.1.1-2
  Candidate: 4.1.1-2
  Version table:
 *** 4.1.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libncursesw6:
  Installed: 6.5+20250216-2
  Candidate: 6.5+20250216-2
  Version table:
 *** 6.5+20250216-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libproc2-0:
  Installed: 2:4.0.4-9
  Candidate: 2:4.0.4-9
  Version table:
 *** 2:4.0.4-9 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libsystemd0:
  Installed: 257.13-1~deb13u1
  Candidate: 257.13-1~deb13u1
  Version table:
 *** 257.13-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     257.8-1~deb13u2 500
        500 http://deb.debian.org/debian trixie-updates/main arm64 Packages
libtinfo6:
  Installed: 6.5+20250216-2
  Candidate: 6.5+20250216-2
  Version table:
 *** 6.5+20250216-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
init-system-helpers:
  Installed: 1.69~deb13u1
  Candidate: 1.69~deb13u1
  Version table:
 *** 1.69~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
gir1.2-atk-1.0:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-cairo-1.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gdkpixbuf-2.0:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-gio-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-pango-1.0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-xlib-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
libgtk-3-0t64:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgtk-3-common:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
gir1.2-atk-1.0:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-cairo-1.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gdkpixbuf-2.0:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-gio-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-pango-1.0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-xlib-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
libgtk-3-0t64:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgtk-3-common:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
libatk-bridge2.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatk1.0-dev:
  Installed: (none)
  Candidate: 2.56.2-1+deb13u1
  Version table:
     2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libatspi2.0-dev:
  Installed: (none)
  Candidate: 2.56.2-1+deb13u1
  Version table:
     2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
gir1.2-atk-1.0:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-gobject-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libatk1.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo-gobject2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo-script-interpreter2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig-dev:
  Installed: (none)
  Candidate: 2.15.0-2.3
  Version table:
     2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfreetype-dev:
  Installed: (none)
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
     2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpixman-1-dev:
  Installed: (none)
  Candidate: 0.44.0-3
  Version table:
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng-dev:
  Installed: (none)
  Candidate: 1.6.48-1+deb13u5
  Version table:
     1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libsm-dev:
  Installed: 2:1.2.6-1
  Candidate: 2:1.2.6-1
  Version table:
 *** 2:1.2.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0-dev:
  Installed: (none)
  Candidate: 1.17.0-2+b1
  Version table:
     1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcb-shm0-dev:
  Installed: (none)
  Candidate: 1.17.0-2+b1
  Version table:
     1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcb1-dev:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext-dev:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender-dev:
  Installed: (none)
  Candidate: 1:0.9.12-1
  Version table:
     1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libegl-dev:
  Installed: (none)
  Candidate: 1.7.0-1+b2
  Version table:
     1.7.0-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglvnd-dev:
  Installed: (none)
  Candidate: 1.7.0-1+b2
  Version table:
     1.7.0-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libegl-dev:
  Installed: (none)
  Candidate: 1.7.0-1+b2
  Version table:
     1.7.0-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libepoxy0:
  Installed: 1.5.10-2
  Candidate: 1.5.10-2
  Version table:
 *** 1.5.10-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgl-dev:
  Installed: 1.7.0-1+b2
  Candidate: 1.7.0-1+b2
  Version table:
 *** 1.7.0-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libexpat1-dev:
  Installed: 2.7.1-2
  Candidate: 2.7.1-2
  Version table:
 *** 2.7.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype-dev:
  Installed: (none)
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
     2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
uuid-dev:
  Installed: 2.41-5
  Candidate: 2.41-5
  Version table:
 *** 2.41-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfribidi0:
  Installed: 1.0.16-1
  Candidate: 1.0.16-1
  Version table:
 *** 1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-gdkpixbuf-2.0:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgdk-pixbuf-2.0-0:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgdk-pixbuf2.0-bin:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libjpeg-dev:
  Installed: (none)
  Candidate: 1:2.1.5-4
  Version table:
     1:2.1.5-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng-dev:
  Installed: (none)
  Candidate: 1.6.48-1+deb13u5
  Version table:
     1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libtiff-dev:
  Installed: (none)
  Candidate: 4.7.0-3+deb13u2
  Version table:
     4.7.0-3+deb13u2 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
shared-mime-info:
  Installed: 2.4-5+b2
  Candidate: 2.4-5+b2
  Version table:
 *** 2.4-5+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-gio-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gmodule-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
girepository-tools:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgio-2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-bin:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-dev-bin:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
gir1.2-pango-1.0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcairo2-dev:
  Installed: (none)
  Candidate: 1.18.4-1+b1
  Version table:
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig-dev:
  Installed: (none)
  Candidate: 2.15.0-2.3
  Version table:
     2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfreetype-dev:
  Installed: (none)
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
     2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfribidi-dev:
  Installed: (none)
  Candidate: 1.0.16-1
  Version table:
     1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libharfbuzz-dev:
  Installed: (none)
  Candidate: 10.2.0-1+deb13u1
  Version table:
     10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangocairo-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoxft-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libsysprof-capture-4-dev:
  Installed: (none)
  Candidate: 48.0-2
  Version table:
     48.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libthai-dev:
  Installed: (none)
  Candidate: 0.1.29-2+b1
  Version table:
     0.1.29-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxft-dev:
  Installed: (none)
  Candidate: 2.3.6-1+b4
  Version table:
     2.3.6-1+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxrender-dev:
  Installed: (none)
  Candidate: 1:0.9.12-1
  Version table:
     1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
pango1.0-tools:
  Installed: (none)
  Candidate: 1.56.3-1
  Version table:
     1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-server0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-cursor0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-egl1:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-bin:
  Installed: (none)
  Candidate: 1.23.1-3
  Version table:
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi-dev:
  Installed: (none)
  Candidate: 3.4.8-2
  Version table:
     3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxau-dev:
  Installed: 1:1.0.11-1
  Candidate: 1:1.0.11-1
  Version table:
 *** 1:1.0.11-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxdmcp-dev:
  Installed: 1:1.1.5-1
  Candidate: 1:1.1.5-1
  Version table:
 *** 1:1.1.5-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
xtrans-dev:
  Installed: 1.4.0-1
  Candidate: 1.4.0-1
  Version table:
 *** 1.4.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libxcb1-dev:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcomposite1:
  Installed: 1:0.4.6-1
  Candidate: 1:0.4.6-1
  Version table:
 *** 1:0.4.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes-dev:
  Installed: (none)
  Candidate: 1:6.0.0-2+b4
  Version table:
     1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libxext-dev:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcursor1:
  Installed: 1:1.2.3-1
  Candidate: 1:1.2.3-1
  Version table:
 *** 1:1.2.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender-dev:
  Installed: (none)
  Candidate: 1:0.9.12-1
  Version table:
     1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxfixes-dev:
  Installed: (none)
  Candidate: 1:6.0.0-2+b4
  Version table:
     1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxdamage1:
  Installed: 1:1.1.6-1+b2
  Candidate: 1:1.1.6-1+b2
  Version table:
 *** 1:1.1.6-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes-dev:
  Installed: (none)
  Candidate: 1:6.0.0-2+b4
  Version table:
     1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes3:
  Installed: 1:6.0.0-2+b4
  Candidate: 1:6.0.0-2+b4
  Version table:
 *** 1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libxi6:
  Installed: 2:1.8.2-1
  Candidate: 2:1.8.2-1
  Version table:
 *** 2:1.8.2-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext-dev:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes-dev:
  Installed: (none)
  Candidate: 1:6.0.0-2+b4
  Version table:
     1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
xorg-sgml-doctools:
  Installed: 1:1.11-1.1
  Candidate: 1:1.11-1.1
  Version table:
 *** 1:1.11-1.1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libxinerama1:
  Installed: 2:1.1.4-3+b4
  Candidate: 2:1.1.4-3+b4
  Version table:
 *** 2:1.1.4-3+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext-dev:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libxkbcommon0:
  Installed: 1.7.0-2
  Candidate: 1.7.0-2
  Version table:
 *** 1.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrandr2:
  Installed: 2:1.5.4-1+b3
  Candidate: 2:1.5.4-1+b3
  Version table:
 *** 2:1.5.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext-dev:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libxrender-dev:
  Installed: (none)
  Candidate: 1:0.9.12-1
  Version table:
     1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
pkgconf-bin:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcloudproviders0:
  Installed: 0.3.6-2
  Candidate: 0.3.6-2
  Version table:
 *** 0.3.6-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
gir1.2-cloudproviders-0.3.0:
  Installed: (none)
  Candidate: 0.3.6-2
  Version table:
     0.3.6-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
gir1.2-gio-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-glib-2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
dconf-gsettings-backend:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gsettings-backend:
  Installed: (none)
  Candidate: (none)
  Version table:
dconf-gsettings-backend:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gsettings-backend:
  Installed: (none)
  Candidate: (none)
  Version table:
adwaita-icon-theme:
  Installed: 48.1-1
  Candidate: 48.1-1
  Version table:
 *** 48.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
hicolor-icon-theme:
  Installed: 0.18-2
  Candidate: 0.18-2
  Version table:
 *** 0.18-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
shared-mime-info:
  Installed: 2.4-5+b2
  Candidate: 2.4-5+b2
  Version table:
 *** 2.4-5+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatk-bridge2.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatk1.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo-gobject2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcloudproviders0:
  Installed: 0.3.6-2
  Candidate: 0.3.6-2
  Version table:
 *** 0.3.6-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcolord2:
  Installed: 1.4.7-3
  Candidate: 1.4.7-3
  Version table:
 *** 1.4.7-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcups2t64:
  Installed: 2.4.10-3+rpt2+deb13u1
  Candidate: 2.4.10-3+rpt2+deb13u1
  Version table:
 *** 2.4.10-3+rpt2+deb13u1 100
        100 /var/lib/dpkg/status
     2.4.10-3+deb13u2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
     2.4.10-3+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
libepoxy0:
  Installed: 1.5.10-2
  Candidate: 1.5.10-2
  Version table:
 *** 1.5.10-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfribidi0:
  Installed: 1.0.16-1
  Candidate: 1.0.16-1
  Version table:
 *** 1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgdk-pixbuf-2.0-0:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangocairo-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-cursor0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-egl1:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcomposite1:
  Installed: 1:0.4.6-1
  Candidate: 1:0.4.6-1
  Version table:
 *** 1:0.4.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcursor1:
  Installed: 1:1.2.3-1
  Candidate: 1:1.2.3-1
  Version table:
 *** 1:1.2.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxdamage1:
  Installed: 1:1.1.6-1+b2
  Candidate: 1:1.1.6-1+b2
  Version table:
 *** 1:1.1.6-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes3:
  Installed: 1:6.0.0-2+b4
  Candidate: 1:6.0.0-2+b4
  Version table:
 *** 1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxi6:
  Installed: 2:1.8.2-1
  Candidate: 2:1.8.2-1
  Version table:
 *** 2:1.8.2-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxinerama1:
  Installed: 2:1.1.4-3+b4
  Candidate: 2:1.1.4-3+b4
  Version table:
 *** 2:1.1.4-3+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxkbcommon0:
  Installed: 1.7.0-2
  Candidate: 1.7.0-2
  Version table:
 *** 1.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrandr2:
  Installed: 2:1.5.4-1+b3
  Candidate: 2:1.5.4-1+b3
  Version table:
 *** 2:1.5.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgtk-3-common:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
adwaita-icon-theme:
  Installed: 48.1-1
  Candidate: 48.1-1
  Version table:
 *** 48.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
hicolor-icon-theme:
  Installed: 0.18-2
  Candidate: 0.18-2
  Version table:
 *** 0.18-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
shared-mime-info:
  Installed: 2.4-5+b2
  Candidate: 2.4-5+b2
  Version table:
 *** 2.4-5+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatk-bridge2.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatk1.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo-gobject2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcloudproviders0:
  Installed: 0.3.6-2
  Candidate: 0.3.6-2
  Version table:
 *** 0.3.6-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcolord2:
  Installed: 1.4.7-3
  Candidate: 1.4.7-3
  Version table:
 *** 1.4.7-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcups2t64:
  Installed: 2.4.10-3+rpt2+deb13u1
  Candidate: 2.4.10-3+rpt2+deb13u1
  Version table:
 *** 2.4.10-3+rpt2+deb13u1 100
        100 /var/lib/dpkg/status
     2.4.10-3+deb13u2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
     2.4.10-3+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
libepoxy0:
  Installed: 1.5.10-2
  Candidate: 1.5.10-2
  Version table:
 *** 1.5.10-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfribidi0:
  Installed: 1.0.16-1
  Candidate: 1.0.16-1
  Version table:
 *** 1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgdk-pixbuf-2.0-0:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangocairo-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-cursor0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-egl1:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcomposite1:
  Installed: 1:0.4.6-1
  Candidate: 1:0.4.6-1
  Version table:
 *** 1:0.4.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcursor1:
  Installed: 1:1.2.3-1
  Candidate: 1:1.2.3-1
  Version table:
 *** 1:1.2.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxdamage1:
  Installed: 1:1.1.6-1+b2
  Candidate: 1:1.1.6-1+b2
  Version table:
 *** 1:1.1.6-1+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes3:
  Installed: 1:6.0.0-2+b4
  Candidate: 1:6.0.0-2+b4
  Version table:
 *** 1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxi6:
  Installed: 2:1.8.2-1
  Candidate: 2:1.8.2-1
  Version table:
 *** 2:1.8.2-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxinerama1:
  Installed: 2:1.1.4-3+b4
  Candidate: 2:1.1.4-3+b4
  Version table:
 *** 2:1.1.4-3+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxkbcommon0:
  Installed: 1.7.0-2
  Candidate: 1.7.0-2
  Version table:
 *** 1.7.0-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrandr2:
  Installed: 2:1.5.4-1+b3
  Candidate: 2:1.5.4-1+b3
  Version table:
 *** 2:1.5.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgtk-3-common:
  Installed: 1:3.24.49-3+rpt8
  Candidate: 1:3.24.49-3+rpt8
  Version table:
 *** 1:3.24.49-3+rpt8 100
        100 /var/lib/dpkg/status
     3.24.49-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
liblzo2-2:
  Installed: 2.10-3+b1
  Candidate: 2.10-3+b1
  Version table:
 *** 2.10-3+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
liblzo2-2:
  Installed: 2.10-3+b1
  Candidate: 2.10-3+b1
  Version table:
 *** 2.10-3+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpixman-1-0:
  Installed: 0.46.4-1+rpt1
  Candidate: 0.46.4-1+rpt1
  Version table:
 *** 0.46.4-1+rpt1 100
        100 /var/lib/dpkg/status
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-shm0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb1:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpixman-1-0:
  Installed: 0.46.4-1+rpt1
  Candidate: 0.46.4-1+rpt1
  Version table:
 *** 0.46.4-1+rpt1 100
        100 /var/lib/dpkg/status
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-shm0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb1:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libexpat1-dev:
  Installed: 2.7.1-2
  Candidate: 2.7.1-2
  Version table:
 *** 2.7.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype-dev:
  Installed: (none)
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
     2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
uuid-dev:
  Installed: 2.41-5
  Candidate: 2.41-5
  Version table:
 *** 2.41-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libbrotli-dev:
  Installed: (none)
  Candidate: 1.1.0-2+b7
  Version table:
     1.1.0-2+b7 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libbz2-dev:
  Installed: (none)
  Candidate: 1.0.8-6
  Version table:
     1.0.8-6 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6-dev:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libpng-dev:
  Installed: (none)
  Candidate: 1.6.48-1+deb13u5
  Version table:
     1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
zlib1g-dev:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libz-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
girepository-tools:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgio-2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-bin:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-dev-bin:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpixman-1-0:
  Installed: 0.46.4-1+rpt1
  Candidate: 0.46.4-1+rpt1
  Version table:
 *** 0.46.4-1+rpt1 100
        100 /var/lib/dpkg/status
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g-dev:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libsm6:
  Installed: 2:1.2.6-1
  Candidate: 2:1.2.6-1
  Version table:
 *** 2:1.2.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libice-dev:
  Installed: 2:1.1.1-1
  Candidate: 2:1.1.1-1
  Version table:
 *** 2:1.1.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
uuid-dev:
  Installed: 2.41-5
  Candidate: 2.41-5
  Version table:
 *** 2.41-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxau-dev:
  Installed: 1:1.0.11-1
  Candidate: 1:1.0.11-1
  Version table:
 *** 1:1.0.11-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxdmcp-dev:
  Installed: 1:1.1.5-1
  Candidate: 1:1.1.5-1
  Version table:
 *** 1:1.1.5-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
xtrans-dev:
  Installed: 1.4.0-1
  Candidate: 1.4.0-1
  Version table:
 *** 1.4.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libxcb1-dev:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb1-dev:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-shm0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb1-dev:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb1:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxau-dev:
  Installed: 1:1.0.11-1
  Candidate: 1:1.0.11-1
  Version table:
 *** 1:1.0.11-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxdmcp-dev:
  Installed: 1:1.1.5-1
  Candidate: 1:1.1.5-1
  Version table:
 *** 1:1.1.5-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
gtk-update-icon-cache:
  Installed: 4.18.6+ds-2
  Candidate: 4.18.6+ds-2
  Version table:
 *** 4.18.6+ds-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
hicolor-icon-theme:
  Installed: 0.18-2
  Candidate: 0.18-2
  Version table:
 *** 0.18-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgcc-s1:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libstdc++6:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxml2:
  Installed: 2.12.7+dfsg+really2.9.14-2.1+deb13u2
  Candidate: 2.12.7+dfsg+really2.9.14-2.1+deb13u2
  Version table:
 *** 2.12.7+dfsg+really2.9.14-2.1+deb13u2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     2.12.7+dfsg+really2.9.14-2.1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
libatk1.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatspi2.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libdbus-1-3:
  Installed: 1.16.2-2
  Candidate: 1.16.2-2
  Version table:
 *** 1.16.2-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
at-spi2-common:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libgcc-s1:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgcc-s1:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpixman-1-0:
  Installed: 0.46.4-1+rpt1
  Candidate: 0.46.4-1+rpt1
  Version table:
 *** 0.46.4-1+rpt1 100
        100 /var/lib/dpkg/status
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-shm0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb1:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpixman-1-0:
  Installed: 0.46.4-1+rpt1
  Candidate: 0.46.4-1+rpt1
  Version table:
 *** 0.46.4-1+rpt1 100
        100 /var/lib/dpkg/status
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-shm0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb1:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
liblcms2-2:
  Installed: 2.16-2+deb13u2
  Candidate: 2.16-2+deb13u2
  Version table:
 *** 2.16-2+deb13u2 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libudev1:
  Installed: 257.13-1~deb13u1
  Candidate: 257.13-1~deb13u1
  Version table:
 *** 257.13-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     257.8-1~deb13u2 500
        500 http://deb.debian.org/debian trixie-updates/main arm64 Packages
libavahi-client3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-common3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgnutls30t64:
  Installed: 3.8.9-3+deb13u4
  Candidate: 3.8.9-3+deb13u4
  Version table:
 *** 3.8.9-3+deb13u4 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     3.8.9-3+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgssapi-krb5-2:
  Installed: 1.21.3-5+deb13u1
  Candidate: 1.21.3-5+deb13u1
  Version table:
 *** 1.21.3-5+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     1.21.3-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-client3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-common3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgnutls30t64:
  Installed: 3.8.9-3+deb13u4
  Candidate: 3.8.9-3+deb13u4
  Version table:
 *** 3.8.9-3+deb13u4 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     3.8.9-3+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgssapi-krb5-2:
  Installed: 1.21.3-5+deb13u1
  Candidate: 1.21.3-5+deb13u1
  Version table:
 *** 1.21.3-5+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     1.21.3-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-client3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-common3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgnutls30t64:
  Installed: 3.8.9-3+deb13u4
  Candidate: 3.8.9-3+deb13u4
  Version table:
 *** 3.8.9-3+deb13u4 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     3.8.9-3+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgssapi-krb5-2:
  Installed: 1.21.3-5+deb13u1
  Candidate: 1.21.3-5+deb13u1
  Version table:
 *** 1.21.3-5+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     1.21.3-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libexpat1:
  Installed: 2.7.1-2
  Candidate: 2.7.1-2
  Version table:
 *** 2.7.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
fontconfig-config:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgdk-pixbuf2.0-common:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian-security trixie-security/main armhf Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
shared-mime-info:
  Installed: 2.4-5+b2
  Candidate: 2.4-5+b2
  Version table:
 *** 2.4-5+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libjpeg62-turbo:
  Installed: 1:2.1.5-4
  Candidate: 1:2.1.5-4
  Version table:
 *** 1:2.1.5-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libtiff6:
  Installed: 4.7.0-3+deb13u2
  Candidate: 4.7.0-3+deb13u2
  Version table:
 *** 4.7.0-3+deb13u2 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatomic1:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libmount1:
  Installed: 2.41-5
  Candidate: 2.41-5
  Version table:
 *** 2.41-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpcre2-8-0:
  Installed: 10.46-1~deb13u1
  Candidate: 10.46-1~deb13u1
  Version table:
 *** 10.46-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libselinux1:
  Installed: 3.8.1-1
  Candidate: 3.8.1-1
  Version table:
 *** 3.8.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgraphite2-3:
  Installed: 1.3.14-2+b1
  Candidate: 1.3.14-2+b1
  Version table:
 *** 1.3.14-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
fontconfig:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfribidi0:
  Installed: 1.0.16-1
  Candidate: 1.0.16-1
  Version table:
 *** 1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libthai0:
  Installed: 0.1.29-2+b1
  Candidate: 0.1.29-2+b1
  Version table:
 *** 0.1.29-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcb1:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-data:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes3:
  Installed: 1:6.0.0-2+b4
  Candidate: 1:6.0.0-2+b4
  Version table:
 *** 1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
xkb-data:
  Installed: 2.42-1
  Candidate: 2.42-1
  Version table:
 *** 2.42-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
dconf-gsettings-backend:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gsettings-backend:
  Installed: (none)
  Candidate: (none)
  Version table:
dconf-gsettings-backend:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gsettings-backend:
  Installed: (none)
  Candidate: (none)
  Version table:
gtk-update-icon-cache:
  Installed: 4.18.6+ds-2
  Candidate: 4.18.6+ds-2
  Version table:
 *** 4.18.6+ds-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
hicolor-icon-theme:
  Installed: 0.18-2
  Candidate: 0.18-2
  Version table:
 *** 0.18-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgcc-s1:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libstdc++6:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxml2:
  Installed: 2.12.7+dfsg+really2.9.14-2.1+deb13u2
  Candidate: 2.12.7+dfsg+really2.9.14-2.1+deb13u2
  Version table:
 *** 2.12.7+dfsg+really2.9.14-2.1+deb13u2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     2.12.7+dfsg+really2.9.14-2.1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
libatk1.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatspi2.0-0t64:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libdbus-1-3:
  Installed: 1.16.2-2
  Candidate: 1.16.2-2
  Version table:
 *** 1.16.2-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
at-spi2-common:
  Installed: 2.56.2-1+deb13u1
  Candidate: 2.56.2-1+deb13u1
  Version table:
 *** 2.56.2-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libgcc-s1:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgcc-s1:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpixman-1-0:
  Installed: 0.46.4-1+rpt1
  Candidate: 0.46.4-1+rpt1
  Version table:
 *** 0.46.4-1+rpt1 100
        100 /var/lib/dpkg/status
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-shm0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb1:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpixman-1-0:
  Installed: 0.46.4-1+rpt1
  Candidate: 0.46.4-1+rpt1
  Version table:
 *** 0.46.4-1+rpt1 100
        100 /var/lib/dpkg/status
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-shm0:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb1:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
liblcms2-2:
  Installed: 2.16-2+deb13u2
  Candidate: 2.16-2+deb13u2
  Version table:
 *** 2.16-2+deb13u2 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libudev1:
  Installed: 257.13-1~deb13u1
  Candidate: 257.13-1~deb13u1
  Version table:
 *** 257.13-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     257.8-1~deb13u2 500
        500 http://deb.debian.org/debian trixie-updates/main arm64 Packages
libavahi-client3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-common3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgnutls30t64:
  Installed: 3.8.9-3+deb13u4
  Candidate: 3.8.9-3+deb13u4
  Version table:
 *** 3.8.9-3+deb13u4 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     3.8.9-3+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgssapi-krb5-2:
  Installed: 1.21.3-5+deb13u1
  Candidate: 1.21.3-5+deb13u1
  Version table:
 *** 1.21.3-5+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     1.21.3-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-client3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-common3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgnutls30t64:
  Installed: 3.8.9-3+deb13u4
  Candidate: 3.8.9-3+deb13u4
  Version table:
 *** 3.8.9-3+deb13u4 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     3.8.9-3+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgssapi-krb5-2:
  Installed: 1.21.3-5+deb13u1
  Candidate: 1.21.3-5+deb13u1
  Version table:
 *** 1.21.3-5+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     1.21.3-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-client3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libavahi-common3:
  Installed: 0.8-16
  Candidate: 0.8-16
  Version table:
 *** 0.8-16 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgnutls30t64:
  Installed: 3.8.9-3+deb13u4
  Candidate: 3.8.9-3+deb13u4
  Version table:
 *** 3.8.9-3+deb13u4 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     3.8.9-3+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgssapi-krb5-2:
  Installed: 1.21.3-5+deb13u1
  Candidate: 1.21.3-5+deb13u1
  Version table:
 *** 1.21.3-5+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        100 /var/lib/dpkg/status
     1.21.3-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libexpat1:
  Installed: 2.7.1-2
  Candidate: 2.7.1-2
  Version table:
 *** 2.7.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
fontconfig-config:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgdk-pixbuf2.0-common:
  Installed: 2.42.12+dfsg-4+deb13u1
  Candidate: 2.42.12+dfsg-4+deb13u1
  Version table:
 *** 2.42.12+dfsg-4+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian-security trixie-security/main armhf Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
shared-mime-info:
  Installed: 2.4-5+b2
  Candidate: 2.4-5+b2
  Version table:
 *** 2.4-5+b2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libjpeg62-turbo:
  Installed: 1:2.1.5-4
  Candidate: 1:2.1.5-4
  Version table:
 *** 1:2.1.5-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpng16-16t64:
  Installed: 1.6.48-1+deb13u5
  Candidate: 1.6.48-1+deb13u5
  Version table:
 *** 1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libtiff6:
  Installed: 4.7.0-3+deb13u2
  Candidate: 4.7.0-3+deb13u2
  Version table:
 *** 4.7.0-3+deb13u2 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libatomic1:
  Installed: 14.2.0-19
  Candidate: 14.2.0-19
  Version table:
 *** 14.2.0-19 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libmount1:
  Installed: 2.41-5
  Candidate: 2.41-5
  Version table:
 *** 2.41-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpcre2-8-0:
  Installed: 10.46-1~deb13u1
  Candidate: 10.46-1~deb13u1
  Version table:
 *** 10.46-1~deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libselinux1:
  Installed: 3.8.1-1
  Candidate: 3.8.1-1
  Version table:
 *** 3.8.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
zlib1g:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libgraphite2-3:
  Installed: 1.3.14-2+b1
  Candidate: 1.3.14-2+b1
  Version table:
 *** 1.3.14-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
fontconfig:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfribidi0:
  Installed: 1.0.16-1
  Candidate: 1.0.16-1
  Version table:
 *** 1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libthai0:
  Installed: 0.1.29-2+b1
  Candidate: 0.1.29-2+b1
  Version table:
 *** 0.1.29-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcb1:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-data:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxfixes3:
  Installed: 1:6.0.0-2+b4
  Candidate: 1:6.0.0-2+b4
  Version table:
 *** 1:6.0.0-2+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
xkb-data:
  Installed: 2.42-1
  Candidate: 2.42-1
  Version table:
 *** 2.42-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext6:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
dconf-gsettings-backend:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gsettings-backend:
  Installed: (none)
  Candidate: (none)
  Version table:
dconf-gsettings-backend:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gsettings-backend:
  Installed: (none)
  Candidate: (none)
  Version table:
dconf-service:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
dconf-service:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libdconf1:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
dconf-service:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
dconf-service:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libdconf1:
  Installed: 0.40.0-5
  Candidate: 0.40.0-5
  Version table:
 *** 0.40.0-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-cairo-1.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-fontconfig-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-freetype2-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gio-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gobject-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-harfbuzz-0.0:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
gir1.2-xft-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-xlib-2.0:
  Installed: (none)
  Candidate: (none)
  Version table:
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangocairo-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoxft-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libcairo-gobject2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo-script-interpreter2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig-dev:
  Installed: (none)
  Candidate: 2.15.0-2.3
  Version table:
     2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfreetype-dev:
  Installed: (none)
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
     2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpixman-1-dev:
  Installed: (none)
  Candidate: 0.44.0-3
  Version table:
     0.44.0-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libpng-dev:
  Installed: (none)
  Candidate: 1.6.48-1+deb13u5
  Version table:
     1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libsm-dev:
  Installed: 2:1.2.6-1
  Candidate: 2:1.2.6-1
  Version table:
 *** 2:1.2.6-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxcb-render0-dev:
  Installed: (none)
  Candidate: 1.17.0-2+b1
  Version table:
     1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcb-shm0-dev:
  Installed: (none)
  Candidate: 1.17.0-2+b1
  Version table:
     1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libxcb1-dev:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxext-dev:
  Installed: 2:1.3.4-1+b3
  Candidate: 2:1.3.4-1+b3
  Version table:
 *** 2:1.3.4-1+b3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender-dev:
  Installed: (none)
  Candidate: 1:0.9.12-1
  Version table:
     1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libexpat1-dev:
  Installed: 2.7.1-2
  Candidate: 2.7.1-2
  Version table:
 *** 2.7.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype-dev:
  Installed: (none)
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
     2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
uuid-dev:
  Installed: 2.41-5
  Candidate: 2.41-5
  Version table:
 *** 2.41-5 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libbrotli-dev:
  Installed: (none)
  Candidate: 1.1.0-2+b7
  Version table:
     1.1.0-2+b7 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libbz2-dev:
  Installed: (none)
  Candidate: 1.0.8-6
  Version table:
     1.0.8-6 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6-dev:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libpng-dev:
  Installed: (none)
  Candidate: 1.6.48-1+deb13u5
  Version table:
     1.6.48-1+deb13u5 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
zlib1g-dev:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libz-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libfribidi0:
  Installed: 1.0.16-1
  Candidate: 1.0.16-1
  Version table:
 *** 1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
girepository-tools:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgio-2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-bin:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-dev-bin:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
gir1.2-freetype2-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-gobject-2.0-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
gir1.2-harfbuzz-0.0:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz-icu0:
  Installed: (none)
  Candidate: 10.2.0-1+deb13u1
  Version table:
     10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libharfbuzz-gobject0:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz-subset0:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz-cairo0:
  Installed: (none)
  Candidate: 10.2.0-1+deb13u1
  Version table:
     10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libglib2.0-dev:
  Installed: (none)
  Candidate: 2.84.4-3~deb13u3
  Version table:
     2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libgraphite2-dev:
  Installed: (none)
  Candidate: 1.3.14-2+b1
  Version table:
     1.3.14-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libicu-dev:
  Installed: (none)
  Candidate: 76.1-4
  Version table:
     76.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfreetype-dev:
  Installed: (none)
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
     2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
fontconfig:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfribidi0:
  Installed: 1.0.16-1
  Candidate: 1.0.16-1
  Version table:
 *** 1.0.16-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libthai0:
  Installed: 0.1.29-2+b1
  Candidate: 0.1.29-2+b1
  Version table:
 *** 0.1.29-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libfreetype6:
  Installed: 2.13.3+dfsg-1+deb13u1
  Candidate: 2.13.3+dfsg-1+deb13u1
  Version table:
 *** 2.13.3+dfsg-1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxft2:
  Installed: 2.3.6-1+b4
  Candidate: 2.3.6-1+b4
  Version table:
 *** 2.3.6-1+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libdatrie-dev:
  Installed: (none)
  Candidate: 0.2.13-3+b1
  Version table:
     0.2.13-3+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
pkgconf:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libthai0:
  Installed: 0.1.29-2+b1
  Candidate: 0.1.29-2+b1
  Version table:
 *** 0.1.29-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxau-dev:
  Installed: 1:1.0.11-1
  Candidate: 1:1.0.11-1
  Version table:
 *** 1:1.0.11-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxdmcp-dev:
  Installed: 1:1.1.5-1
  Candidate: 1:1.1.5-1
  Version table:
 *** 1:1.1.5-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
xtrans-dev:
  Installed: 1.4.0-1
  Candidate: 1.4.0-1
  Version table:
 *** 1.4.0-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libxcb1-dev:
  Installed: 1.17.0-2+b1
  Candidate: 1.17.0-2+b1
  Version table:
 *** 1.17.0-2+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxft2:
  Installed: 2.3.6-1+b4
  Candidate: 2.3.6-1+b4
  Version table:
 *** 2.3.6-1+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6-dev:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libfontconfig1-dev:
  Installed: (none)
  Candidate: 2.15.0-2.3
  Version table:
     2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfreetype6-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxrender-dev:
  Installed: (none)
  Candidate: 1:0.9.12-1
  Version table:
     1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
zlib1g-dev:
  Installed: 1:1.3.dfsg+really1.3.1-1+b1
  Candidate: 1:1.3.dfsg+really1.3.1-1+b1
  Version table:
 *** 1:1.3.dfsg+really1.3.1-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libz-dev:
  Installed: (none)
  Candidate: (none)
  Version table:
libxrender1:
  Installed: 1:0.9.12-1
  Candidate: 1:0.9.12-1
  Version table:
 *** 1:0.9.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-dev:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
x11proto-dev:
  Installed: 2024.1-1
  Candidate: 2024.1-1
  Version table:
 *** 2024.1-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        500 http://deb.debian.org/debian trixie/main armhf Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libcairo2:
  Installed: 1.18.4-1+rpt1
  Candidate: 1.18.4-1+rpt1
  Version table:
 *** 1.18.4-1+rpt1 100
        100 /var/lib/dpkg/status
     1.18.4-1+b1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libfontconfig1:
  Installed: 2.15.0-2.3
  Candidate: 2.15.0-2.3
  Version table:
 *** 2.15.0-2.3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libglib2.0-0t64:
  Installed: 2.84.4-3~deb13u3
  Candidate: 2.84.4-3~deb13u3
  Version table:
 *** 2.84.4-3~deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libharfbuzz0b:
  Installed: 10.2.0-1+deb13u1
  Candidate: 10.2.0-1+deb13u1
  Version table:
 *** 10.2.0-1+deb13u1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpango-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangocairo-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoft2-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libpangoxft-1.0-0:
  Installed: 1.56.3-1
  Candidate: 1.56.3-1
  Version table:
 *** 1.56.3-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libx11-6:
  Installed: 2:1.8.12-1
  Candidate: 2:1.8.12-1
  Version table:
 *** 2:1.8.12-1 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxft2:
  Installed: 2.3.6-1+b4
  Candidate: 2.3.6-1+b4
  Version table:
 *** 2.3.6-1+b4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
pkgconf-bin:
  Installed: 1.8.1-4
  Candidate: 1.8.1-4
  Version table:
 *** 1.8.1-4 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libwayland-client0:
  Installed: 1.24.0-2~bpo13+1~rpt1
  Candidate: 1.24.0-2~bpo13+1~rpt1
  Version table:
 *** 1.24.0-2~bpo13+1~rpt1 100
        100 /var/lib/dpkg/status
     1.23.1-3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libc6:
  Installed: 2.41-12+rpt1+deb13u2
  Candidate: 2.41-12+rpt1+deb13u2
  Version table:
 *** 2.41-12+rpt1+deb13u2 100
        100 /var/lib/dpkg/status
     2.41-12+deb13u3 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
libexpat1:
  Installed: 2.7.1-2
  Candidate: 2.7.1-2
  Version table:
 *** 2.7.1-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
libxml2:
  Installed: 2.12.7+dfsg+really2.9.14-2.1+deb13u2
  Candidate: 2.12.7+dfsg+really2.9.14-2.1+deb13u2
  Version table:
 *** 2.12.7+dfsg+really2.9.14-2.1+deb13u2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
     2.12.7+dfsg+really2.9.14-2.1+deb13u1 500
        500 http://deb.debian.org/debian-security trixie-security/main arm64 Packages
libffi8:
  Installed: 3.4.8-2
  Candidate: 3.4.8-2
  Version table:
 *** 3.4.8-2 500
        500 http://deb.debian.org/debian trixie/main arm64 Packages
        100 /var/lib/dpkg/status
Listing...
adduser/stable,stable,now 3.152 all [installed]

adwaita-icon-theme/stable,stable,now 48.1-1 all [installed,automatic]

at-spi2-common/stable,stable,now 2.56.2-1+deb13u1 all [installed,automatic]

base-files/stable,now 13.8+deb13u5 arm64 [installed]

base-files/stable 13.8+deb13u5 armhf

bash/stable,now 5.2.37-2+b9 arm64 [installed]

bash/stable 5.2.37-2+b9 armhf

build-essential/stable,now 12.12 arm64 [installed]

build-essential/stable 12.12 armhf

cpp-aarch64-linux-gnu/stable,now 4:14.2.0-1 arm64 [installed,automatic]

cpp/stable,now 4:14.2.0-1 arm64 [installed,automatic]

cpp/stable 4:14.2.0-1 armhf

dconf-gsettings-backend/stable,now 0.40.0-5 arm64 [installed,automatic]

dconf-gsettings-backend/stable 0.40.0-5 armhf

dconf-service/stable,now 0.40.0-5 arm64 [installed,automatic]

dconf-service/stable 0.40.0-5 armhf

debconf/stable,stable,now 1.5.91 all [installed]

debianutils/stable,now 5.23.2 arm64 [installed]

debianutils/stable 5.23.2 armhf

dnsmasq-base/stable-security,stable,now 2.91-1+deb13u1 arm64 [installed,automatic]

dnsmasq-base/stable-security,stable 2.91-1+deb13u1 armhf

dnsmasq/stable-security,stable-security,stable,stable,now 2.91-1+deb13u1 all [installed,automatic]

dpkg-dev/stable,stable,now 1.22.22 all [installed,automatic]

fontconfig-config/stable,now 2.15.0-2.3 arm64 [installed,automatic]

fontconfig-config/stable 2.15.0-2.3 armhf

fontconfig/stable,now 2.15.0-2.3 arm64 [installed,automatic]

fontconfig/stable 2.15.0-2.3 armhf

g++-14/stable,now 14.2.0-19 arm64 [installed,automatic]

g++-14/stable 14.2.0-19 armhf

g++-aarch64-linux-gnu/stable,now 4:14.2.0-1 arm64 [installed,automatic]

g++/stable,now 4:14.2.0-1 arm64 [installed,automatic]

g++/stable 4:14.2.0-1 armhf

gcc-14/stable,now 14.2.0-19 arm64 [installed,automatic]

gcc-14/stable 14.2.0-19 armhf

gcc-aarch64-linux-gnu/stable,now 4:14.2.0-1 arm64 [installed,automatic]

gcc/stable,now 4:14.2.0-1 arm64 [installed,automatic]

gcc/stable 4:14.2.0-1 armhf

gir1.2-atk-1.0/stable,now 2.56.2-1+deb13u1 arm64 [installed,automatic]

gir1.2-atk-1.0/stable 2.56.2-1+deb13u1 armhf

gir1.2-cloudproviders-0.3.0/stable 0.3.6-2 arm64

gir1.2-cloudproviders-0.3.0/stable 0.3.6-2 armhf

gir1.2-gdkpixbuf-2.0/stable-security,stable,now 2.42.12+dfsg-4+deb13u1 arm64 [installed,automatic]

gir1.2-gdkpixbuf-2.0/stable-security,stable 2.42.12+dfsg-4+deb13u1 armhf

gir1.2-glib-2.0-dev/stable 2.84.4-3~deb13u3 arm64

gir1.2-glib-2.0-dev/stable 2.84.4-3~deb13u3 armhf

gir1.2-gtk-3.0/now 1:3.24.49-3+rpt8 arm64 [installed,local]
gir1.2-gtk-3.0/stable 3.24.49-3 arm64

gir1.2-gtk-3.0/stable 3.24.49-3 armhf

gir1.2-harfbuzz-0.0/stable,now 10.2.0-1+deb13u1 arm64 [installed,automatic]

gir1.2-harfbuzz-0.0/stable 10.2.0-1+deb13u1 armhf

gir1.2-pango-1.0/stable,now 1.56.3-1 arm64 [installed,automatic]

gir1.2-pango-1.0/stable 1.56.3-1 armhf

girepository-tools/stable 2.84.4-3~deb13u3 arm64

girepository-tools/stable 2.84.4-3~deb13u3 armhf

gtk-update-icon-cache/stable,now 4.18.6+ds-2 arm64 [installed,automatic]

gtk-update-icon-cache/stable 4.18.6+ds-2 armhf

haveged/stable-security 1.9.19-12+deb13u1 arm64
haveged/stable 1.9.19-12 arm64

haveged/stable-security 1.9.19-12+deb13u1 armhf
haveged/stable 1.9.19-12 armhf

hicolor-icon-theme/stable,stable,now 0.18-2 all [installed,automatic]

hostapd/stable 2:2.10-24 arm64

hostapd/stable 2:2.10-24 armhf

init-system-helpers/stable,stable,now 1.69~deb13u1 all [installed]

iproute2/stable,now 6.15.0-1 arm64 [installed]

iproute2/stable 6.15.0-1 armhf

iptables/stable 1.8.11-2 arm64

iptables/stable 1.8.11-2 armhf

iw/stable,now 6.9-1+b1 arm64 [installed,automatic]

iw/stable 6.9-1 armhf

libatk-bridge2.0-0t64/stable,now 2.56.2-1+deb13u1 arm64 [installed,automatic]

libatk-bridge2.0-0t64/stable,now 2.56.2-1+deb13u1 armhf [installed,automatic]

libatk-bridge2.0-dev/stable 2.56.2-1+deb13u1 arm64

libatk-bridge2.0-dev/stable 2.56.2-1+deb13u1 armhf

libatk1.0-0t64/stable,now 2.56.2-1+deb13u1 arm64 [installed,automatic]

libatk1.0-0t64/stable,now 2.56.2-1+deb13u1 armhf [installed,automatic]

libatk1.0-dev/stable 2.56.2-1+deb13u1 arm64

libatk1.0-dev/stable 2.56.2-1+deb13u1 armhf

libatomic1/stable,now 14.2.0-19 arm64 [installed,automatic]

libatomic1/stable,now 14.2.0-19 armhf [installed,automatic]

libatspi2.0-0t64/stable,now 2.56.2-1+deb13u1 arm64 [installed,automatic]

libatspi2.0-0t64/stable,now 2.56.2-1+deb13u1 armhf [installed,automatic]

libatspi2.0-dev/stable 2.56.2-1+deb13u1 arm64

libatspi2.0-dev/stable 2.56.2-1+deb13u1 armhf

libaudit1/stable,now 1:4.0.2-2+b2 arm64 [installed]

libaudit1/stable 1:4.0.2-2+b2 armhf

libavahi-client3/stable,now 0.8-16 arm64 [installed,automatic]

libavahi-client3/stable,now 0.8-16 armhf [installed,automatic]

libavahi-common3/stable,now 0.8-16 arm64 [installed,automatic]

libavahi-common3/stable,now 0.8-16 armhf [installed,automatic]

libbluetooth3/now 5.82-1.1+rpt1 arm64 [installed,local]
libbluetooth3/stable 5.82-1.1 arm64

libbluetooth3/stable 5.82-1.1 armhf

libbpf1/stable,now 1:1.5.0-3 arm64 [installed]

libbpf1/stable 1:1.5.0-3 armhf

libbrotli-dev/stable 1.1.0-2+b7 arm64

libbrotli-dev/stable 1.1.0-2+b7 armhf

libbz2-dev/stable 1.0.8-6 arm64

libbz2-dev/stable 1.0.8-6 armhf

libc6-dev/now 2.41-12+rpt1+deb13u2 arm64 [installed,local]
libc6-dev/stable 2.41-12+deb13u3 arm64

libc6-dev/stable 2.41-12+deb13u3 armhf

libc6/now 2.41-12+rpt1+deb13u2 arm64 [installed,local]
libc6/stable 2.41-12+deb13u3 arm64

libc6/now 2.41-12+rpt1+deb13u2 armhf [installed,local]
libc6/stable 2.41-12+deb13u3 armhf

libcairo-gobject2/now 1.18.4-1+rpt1 arm64 [installed,local]
libcairo-gobject2/stable 1.18.4-1+b1 arm64

libcairo-gobject2/now 1.18.4-1+rpt1 armhf [installed,local]
libcairo-gobject2/stable 1.18.4-1+b1 armhf

libcairo-script-interpreter2/now 1.18.4-1+rpt1 arm64 [installed,local]
libcairo-script-interpreter2/stable 1.18.4-1+b1 arm64

libcairo-script-interpreter2/stable 1.18.4-1+b1 armhf

libcairo2-dev/stable 1.18.4-1+b1 arm64

libcairo2-dev/stable 1.18.4-1+b1 armhf

libcairo2/now 1.18.4-1+rpt1 arm64 [installed,local]
libcairo2/stable 1.18.4-1+b1 arm64

libcairo2/now 1.18.4-1+rpt1 armhf [installed,local]
libcairo2/stable 1.18.4-1+b1 armhf

libcap2-bin/stable,now 1:2.75-10+deb13u1+b1 arm64 [installed]

libcap2-bin/stable 1:2.75-10+deb13u1+b1 armhf

libcap2/stable,now 1:2.75-10+deb13u1+b1 arm64 [installed]

libcap2/stable,now 1:2.75-10+deb13u1+b1 armhf [installed,automatic]

libcloudproviders-dev/stable 0.3.6-2 arm64

libcloudproviders-dev/stable 0.3.6-2 armhf

libcloudproviders0/stable,now 0.3.6-2 arm64 [installed,automatic]

libcloudproviders0/stable,now 0.3.6-2 armhf [installed,automatic]

libcolord2/stable,now 1.4.7-3 arm64 [installed,automatic]

libcolord2/stable,now 1.4.7-3 armhf [installed,automatic]

libcups2t64/now 2.4.10-3+rpt2+deb13u1 arm64 [installed,local]
libcups2t64/stable 2.4.10-3+deb13u2 arm64
libcups2t64/stable-security 2.4.10-3+deb13u1 arm64

libcups2t64/now 2.4.10-3+rpt2+deb13u1 armhf [installed,local]
libcups2t64/stable 2.4.10-3+deb13u2 armhf
libcups2t64/stable-security 2.4.10-3+deb13u1 armhf

libcurl3t64-gnutls/stable,now 8.14.1-2+deb13u3 arm64 [installed,automatic]

libcurl3t64-gnutls/stable,now 8.14.1-2+deb13u3 armhf [installed,automatic]

libdatrie-dev/stable 0.2.13-3+b1 arm64

libdatrie-dev/stable 0.2.13-3+b1 armhf

libdb5.3t64/stable,now 5.3.28+dfsg2-9 arm64 [installed]

libdb5.3t64/stable,now 5.3.28+dfsg2-9 armhf [installed,automatic]

libdbus-1-3/stable,now 1.16.2-2 arm64 [installed,automatic]

libdbus-1-3/stable,now 1.16.2-2 armhf [installed,automatic]

libdconf1/stable,now 0.40.0-5 arm64 [installed,automatic]

libdconf1/stable 0.40.0-5 armhf

libegl-dev/stable 1.7.0-1+b2 arm64

libegl-dev/stable 1.7.0-1+b2 armhf

libegl1-mesa-dev/stable 25.0.7-2 arm64

libegl1-mesa-dev/stable 25.0.7-2 armhf

libelf1t64/stable,now 0.192-4 arm64 [installed]

libelf1t64/stable,now 0.192-4 armhf [installed,automatic]

libepoxy-dev/stable 1.5.10-2 arm64

libepoxy-dev/stable 1.5.10-2 armhf

libepoxy0/stable,now 1.5.10-2 arm64 [installed,automatic]

libepoxy0/stable,now 1.5.10-2 armhf [installed,automatic]

libexpat1-dev/stable,now 2.7.1-2 arm64 [installed,automatic]

libexpat1-dev/stable 2.7.1-2 armhf

libexpat1/stable,now 2.7.1-2 arm64 [installed,automatic]

libexpat1/stable,now 2.7.1-2 armhf [installed,automatic]

libffi-dev/stable 3.4.8-2 arm64

libffi-dev/stable 3.4.8-2 armhf

libffi8/stable,now 3.4.8-2 arm64 [installed,automatic]

libffi8/stable,now 3.4.8-2 armhf [installed,automatic]

libfontconfig-dev/stable 2.15.0-2.3 arm64

libfontconfig-dev/stable 2.15.0-2.3 armhf

libfontconfig1-dev/stable 2.15.0-2.3 arm64

libfontconfig1-dev/stable 2.15.0-2.3 armhf

libfontconfig1/stable,now 2.15.0-2.3 arm64 [installed,automatic]

libfontconfig1/stable,now 2.15.0-2.3 armhf [installed,automatic]

libfreetype-dev/stable-security,stable 2.13.3+dfsg-1+deb13u1 arm64

libfreetype-dev/stable-security,stable 2.13.3+dfsg-1+deb13u1 armhf

libfreetype6/stable-security,stable,now 2.13.3+dfsg-1+deb13u1 arm64 [installed,automatic]

libfreetype6/stable-security,stable,now 2.13.3+dfsg-1+deb13u1 armhf [installed,automatic]

libfribidi-dev/stable 1.0.16-1 arm64

libfribidi-dev/stable 1.0.16-1 armhf

libfribidi0/stable,now 1.0.16-1 arm64 [installed,automatic]

libfribidi0/stable,now 1.0.16-1 armhf [installed,automatic]

libgcc-s1/stable,now 14.2.0-19 arm64 [installed]

libgcc-s1/stable,now 14.2.0-19 armhf [installed,automatic]

libgdk-pixbuf-2.0-0/stable-security,stable,now 2.42.12+dfsg-4+deb13u1 arm64 [installed,automatic]

libgdk-pixbuf-2.0-0/stable-security,stable,now 2.42.12+dfsg-4+deb13u1 armhf [installed,automatic]

libgdk-pixbuf-2.0-dev/stable-security,stable 2.42.12+dfsg-4+deb13u1 arm64

libgdk-pixbuf-2.0-dev/stable-security,stable 2.42.12+dfsg-4+deb13u1 armhf

libgdk-pixbuf2.0-bin/stable-security,stable,now 2.42.12+dfsg-4+deb13u1 arm64 [installed,automatic]

libgdk-pixbuf2.0-bin/stable-security,stable 2.42.12+dfsg-4+deb13u1 armhf

libgdk-pixbuf2.0-common/stable-security,stable-security,stable,stable,now 2.42.12+dfsg-4+deb13u1 all [installed,automatic]

libgio-2.0-dev/stable 2.84.4-3~deb13u3 arm64

libgio-2.0-dev/stable 2.84.4-3~deb13u3 armhf

libgl-dev/stable,now 1.7.0-1+b2 arm64 [installed,automatic]

libgl-dev/stable 1.7.0-1+b2 armhf

libglib2.0-0t64/stable,now 2.84.4-3~deb13u3 arm64 [installed,automatic]

libglib2.0-0t64/stable,now 2.84.4-3~deb13u3 armhf [installed,automatic]

libglib2.0-bin/stable,now 2.84.4-3~deb13u3 arm64 [installed,automatic]

libglib2.0-bin/stable 2.84.4-3~deb13u3 armhf

libglib2.0-dev-bin/stable 2.84.4-3~deb13u3 arm64

libglib2.0-dev-bin/stable 2.84.4-3~deb13u3 armhf

libglib2.0-dev/stable 2.84.4-3~deb13u3 arm64

libglib2.0-dev/stable 2.84.4-3~deb13u3 armhf

libglvnd-dev/stable 1.7.0-1+b2 arm64

libglvnd-dev/stable 1.7.0-1+b2 armhf

libgnutls30t64/stable-security,now 3.8.9-3+deb13u4 arm64 [installed,automatic]
libgnutls30t64/stable 3.8.9-3+deb13u3 arm64

libgnutls30t64/stable-security,now 3.8.9-3+deb13u4 armhf [installed,automatic]
libgnutls30t64/stable 3.8.9-3+deb13u3 armhf

libgraphite2-3/stable,now 1.3.14-2+b1 arm64 [installed,automatic]

libgraphite2-3/stable,now 1.3.14-2+b1 armhf [installed,automatic]

libgraphite2-dev/stable 1.3.14-2+b1 arm64

libgraphite2-dev/stable 1.3.14-2+b1 armhf

libgssapi-krb5-2/stable-security,now 1.21.3-5+deb13u1 arm64 [installed]
libgssapi-krb5-2/stable 1.21.3-5 arm64

libgssapi-krb5-2/stable-security,now 1.21.3-5+deb13u1 armhf [installed,automatic]
libgssapi-krb5-2/stable 1.21.3-5 armhf

libgtk-3-0t64/now 1:3.24.49-3+rpt8 arm64 [installed,local]
libgtk-3-0t64/stable 3.24.49-3 arm64

libgtk-3-0t64/now 1:3.24.49-3+rpt8 armhf [installed,local]
libgtk-3-0t64/stable 3.24.49-3 armhf

libgtk-3-common/now 1:3.24.49-3+rpt8 all [installed,local]
libgtk-3-common/stable,stable 3.24.49-3 all

libgtk-3-dev/stable 3.24.49-3 arm64

libgtk-3-dev/stable 3.24.49-3 armhf

libharfbuzz-cairo0/stable 10.2.0-1+deb13u1 arm64

libharfbuzz-cairo0/stable 10.2.0-1+deb13u1 armhf

libharfbuzz-dev/stable 10.2.0-1+deb13u1 arm64

libharfbuzz-dev/stable 10.2.0-1+deb13u1 armhf

libharfbuzz-gobject0/stable,now 10.2.0-1+deb13u1 arm64 [installed,automatic]

libharfbuzz-gobject0/stable 10.2.0-1+deb13u1 armhf

libharfbuzz-icu0/stable 10.2.0-1+deb13u1 arm64

libharfbuzz-icu0/stable 10.2.0-1+deb13u1 armhf

libharfbuzz-subset0/stable,now 10.2.0-1+deb13u1 arm64 [installed,automatic]

libharfbuzz-subset0/stable 10.2.0-1+deb13u1 armhf

libharfbuzz0b/stable,now 10.2.0-1+deb13u1 arm64 [installed,automatic]

libharfbuzz0b/stable,now 10.2.0-1+deb13u1 armhf [installed,automatic]

libhavege2/stable-security 1.9.19-12+deb13u1 arm64
libhavege2/stable 1.9.19-12 arm64

libhavege2/stable-security 1.9.19-12+deb13u1 armhf
libhavege2/stable 1.9.19-12 armhf

libice-dev/stable,now 2:1.1.1-1 arm64 [installed,automatic]

libice-dev/stable 2:1.1.1-1 armhf

libicu-dev/stable 76.1-4 arm64

libicu-dev/stable 76.1-4 armhf

libip4tc2/stable 1.8.11-2 arm64

libip4tc2/stable 1.8.11-2 armhf

libip6tc2/stable 1.8.11-2 arm64

libip6tc2/stable 1.8.11-2 armhf

libjansson4/stable,now 2.14-2+b3 arm64 [installed]

libjansson4/stable 2.14-2+b3 armhf

libjpeg-dev/stable 1:2.1.5-4 arm64

libjpeg-dev/stable 1:2.1.5-4 armhf

libjpeg62-turbo/stable,now 1:2.1.5-4 arm64 [installed,automatic]

libjpeg62-turbo/stable,now 1:2.1.5-4 armhf [installed,automatic]

liblcms2-2/stable-security,stable,now 2.16-2+deb13u2 arm64 [installed,automatic]

liblcms2-2/stable-security,stable,now 2.16-2+deb13u2 armhf [installed,automatic]

liblzo2-2/stable,now 2.10-3+b1 arm64 [installed,automatic]

liblzo2-2/stable 2.10-3+b1 armhf

libmm-glib0/stable,now 1.24.0-1+deb13u1 arm64 [installed,automatic]

libmm-glib0/stable 1.24.0-1+deb13u1 armhf

libmnl0/stable,now 1.0.5-3 arm64 [installed]

libmnl0/stable 1.0.5-3 armhf

libmount1/stable,now 2.41-5 arm64 [installed]

libmount1/stable,now 2.41-5 armhf [installed,automatic]

libncursesw6/stable,now 6.5+20250216-2 arm64 [installed]

libncursesw6/stable,now 6.5+20250216-2 armhf [installed,automatic]

libndp0/stable,now 1.9-1+b1 arm64 [installed,automatic]

libndp0/stable 1.9-1+b1 armhf

libnetfilter-conntrack3/stable,now 1.1.0-1 arm64 [installed,automatic]

libnetfilter-conntrack3/stable 1.1.0-1 armhf

libnetplan1/now 1.1.2-7+rpt1 arm64 [installed,local]
libnetplan1/stable 1.1.2-7 arm64

libnetplan1/stable 1.1.2-7 armhf

libnewt0.52/stable,now 0.52.25-1 arm64 [installed]

libnewt0.52/stable 0.52.25-1 armhf

libnfnetlink0/stable,now 1.0.2-3 arm64 [installed,automatic]

libnfnetlink0/stable 1.0.2-3 armhf

libnftnl11/stable,now 1.2.9-1 arm64 [installed]

libnftnl11/stable 1.2.9-1 armhf

libnl-3-200/stable,now 3.7.0-2 arm64 [installed,automatic]

libnl-3-200/stable 3.7.0-2 armhf

libnl-genl-3-200/stable,now 3.7.0-2 arm64 [installed,automatic]

libnl-genl-3-200/stable 3.7.0-2 armhf

libnl-route-3-200/stable,now 3.7.0-2 arm64 [installed,automatic]

libnl-route-3-200/stable 3.7.0-2 armhf

libnm0/now 1.52.1-1+rpt4 arm64 [installed,local]
libnm0/stable 1.52.1-1 arm64

libnm0/stable 1.52.1-1 armhf

libpango-1.0-0/stable,now 1.56.3-1 arm64 [installed,automatic]

libpango-1.0-0/stable,now 1.56.3-1 armhf [installed,automatic]

libpango1.0-dev/stable 1.56.3-1 arm64

libpango1.0-dev/stable 1.56.3-1 armhf

libpangocairo-1.0-0/stable,now 1.56.3-1 arm64 [installed,automatic]

libpangocairo-1.0-0/stable,now 1.56.3-1 armhf [installed,automatic]

libpangoft2-1.0-0/stable,now 1.56.3-1 arm64 [installed,automatic]

libpangoft2-1.0-0/stable,now 1.56.3-1 armhf [installed,automatic]

libpangoxft-1.0-0/stable,now 1.56.3-1 arm64 [installed,automatic]

libpangoxft-1.0-0/stable 1.56.3-1 armhf

libpcre2-8-0/stable,now 10.46-1~deb13u1 arm64 [installed]

libpcre2-8-0/stable,now 10.46-1~deb13u1 armhf [installed,automatic]

libpixman-1-0/now 0.46.4-1+rpt1 arm64 [installed,local]
libpixman-1-0/stable 0.44.0-3 arm64

libpixman-1-0/now 0.46.4-1+rpt1 armhf [installed,local]
libpixman-1-0/stable 0.44.0-3 armhf

libpixman-1-dev/stable 0.44.0-3 arm64

libpixman-1-dev/stable 0.44.0-3 armhf

libpng-dev/stable-security,stable 1.6.48-1+deb13u5 arm64

libpng-dev/stable-security,stable 1.6.48-1+deb13u5 armhf

libpng16-16t64/stable-security,stable,now 1.6.48-1+deb13u5 arm64 [installed,automatic]

libpng16-16t64/stable-security,stable,now 1.6.48-1+deb13u5 armhf [installed,automatic]

libproc2-0/stable,now 2:4.0.4-9 arm64 [installed]

libproc2-0/stable 2:4.0.4-9 armhf

libpsl5t64/stable,now 0.21.2-1.1+b1 arm64 [installed,automatic]

libpsl5t64/stable,now 0.21.2-1.1+b1 armhf [installed,automatic]

libqrencode-dev/stable 4.1.1-2 arm64

libqrencode-dev/stable 4.1.1-2 armhf

libqrencode4/stable,now 4.1.1-2 arm64 [installed,automatic]

libqrencode4/stable 4.1.1-2 armhf

libreadline8t64/stable,now 8.2-6 arm64 [installed]

libreadline8t64/stable,now 8.2-6 armhf [installed,automatic]

libselinux1/stable,now 3.8.1-1 arm64 [installed]

libselinux1/stable,now 3.8.1-1 armhf [installed,automatic]

libsm-dev/stable,now 2:1.2.6-1 arm64 [installed,automatic]

libsm-dev/stable 2:1.2.6-1 armhf

libsm6/stable,now 2:1.2.6-1 arm64 [installed,automatic]

libsm6/stable 2:1.2.6-1 armhf

libssl3t64/stable,now 3.5.6-1~deb13u1 arm64 [installed]
libssl3t64/stable-security 3.5.5-1~deb13u2 arm64

libssl3t64/stable,now 3.5.6-1~deb13u1 armhf [installed,automatic]
libssl3t64/stable-security 3.5.5-1~deb13u2 armhf

libstdc++6/stable,now 14.2.0-19 arm64 [installed]

libstdc++6/stable,now 14.2.0-19 armhf [installed,automatic]

libsysprof-capture-4-dev/stable 48.0-2 arm64

libsysprof-capture-4-dev/stable 48.0-2 armhf

libsystemd0/stable,now 257.13-1~deb13u1 arm64 [installed]
libsystemd0/stable-updates 257.8-1~deb13u2 arm64

libsystemd0/stable,now 257.13-1~deb13u1 armhf [installed,automatic]
libsystemd0/stable-updates 257.8-1~deb13u2 armhf

libteamdctl0/stable,now 1.31-1+b2 arm64 [installed,automatic]

libteamdctl0/stable 1.31-1+b2 armhf

libthai-dev/stable 0.1.29-2+b1 arm64

libthai-dev/stable 0.1.29-2+b1 armhf

libthai0/stable,now 0.1.29-2+b1 arm64 [installed,automatic]

libthai0/stable,now 0.1.29-2+b1 armhf [installed,automatic]

libtiff-dev/stable-security,stable 4.7.0-3+deb13u2 arm64

libtiff-dev/stable-security,stable 4.7.0-3+deb13u2 armhf

libtiff6/stable-security,stable,now 4.7.0-3+deb13u2 arm64 [installed,automatic]

libtiff6/stable-security,stable,now 4.7.0-3+deb13u2 armhf [installed,automatic]

libtinfo6/stable,now 6.5+20250216-2 arm64 [installed]

libtinfo6/stable,now 6.5+20250216-2 armhf [installed,automatic]

libtirpc3t64/stable,now 1.3.6+ds-1 arm64 [installed]

libtirpc3t64/stable 1.3.6+ds-1 armhf

libudev1/stable,now 257.13-1~deb13u1 arm64 [installed]
libudev1/stable-updates 257.8-1~deb13u2 arm64

libudev1/stable,now 257.13-1~deb13u1 armhf [installed,automatic]
libudev1/stable-updates 257.8-1~deb13u2 armhf

libwayland-bin/stable 1.23.1-3 arm64

libwayland-bin/stable 1.23.1-3 armhf

libwayland-client0/now 1.24.0-2~bpo13+1~rpt1 arm64 [installed,local]
libwayland-client0/stable 1.23.1-3 arm64

libwayland-client0/now 1.24.0-2~bpo13+1~rpt1 armhf [installed,local]
libwayland-client0/stable 1.23.1-3 armhf

libwayland-cursor0/now 1.24.0-2~bpo13+1~rpt1 arm64 [installed,local]
libwayland-cursor0/stable 1.23.1-3 arm64

libwayland-cursor0/now 1.24.0-2~bpo13+1~rpt1 armhf [installed,local]
libwayland-cursor0/stable 1.23.1-3 armhf

libwayland-dev/stable 1.23.1-3 arm64

libwayland-dev/stable 1.23.1-3 armhf

libwayland-egl1/now 1.24.0-2~bpo13+1~rpt1 arm64 [installed,local]
libwayland-egl1/stable 1.23.1-3 arm64

libwayland-egl1/now 1.24.0-2~bpo13+1~rpt1 armhf [installed,local]
libwayland-egl1/stable 1.23.1-3 armhf

libwayland-server0/now 1.24.0-2~bpo13+1~rpt1 arm64 [installed,local]
libwayland-server0/stable 1.23.1-3 arm64

libwayland-server0/now 1.24.0-2~bpo13+1~rpt1 armhf [installed,local]
libwayland-server0/stable 1.23.1-3 armhf

libx11-6/stable,now 2:1.8.12-1 arm64 [installed,automatic]

libx11-6/stable,now 2:1.8.12-1 armhf [installed,automatic]

libx11-data/stable,stable,now 2:1.8.12-1 all [installed,automatic]

libx11-dev/stable,now 2:1.8.12-1 arm64 [installed,automatic]

libx11-dev/stable 2:1.8.12-1 armhf

libxau-dev/stable,now 1:1.0.11-1 arm64 [installed,automatic]

libxau-dev/stable 1:1.0.11-1 armhf

libxcb-render0-dev/stable 1.17.0-2+b1 arm64

libxcb-render0-dev/stable 1.17.0-2+b1 armhf

libxcb-render0/stable,now 1.17.0-2+b1 arm64 [installed,automatic]

libxcb-render0/stable,now 1.17.0-2+b1 armhf [installed,automatic]

libxcb-shm0-dev/stable 1.17.0-2+b1 arm64

libxcb-shm0-dev/stable 1.17.0-2+b1 armhf

libxcb-shm0/stable,now 1.17.0-2+b1 arm64 [installed,automatic]

libxcb-shm0/stable,now 1.17.0-2+b1 armhf [installed,automatic]

libxcb1-dev/stable,now 1.17.0-2+b1 arm64 [installed,automatic]

libxcb1-dev/stable 1.17.0-2+b1 armhf

libxcb1/stable,now 1.17.0-2+b1 arm64 [installed,automatic]

libxcb1/stable,now 1.17.0-2+b1 armhf [installed,automatic]

libxcomposite-dev/stable 1:0.4.6-1 arm64

libxcomposite-dev/stable 1:0.4.6-1 armhf

libxcomposite1/stable,now 1:0.4.6-1 arm64 [installed,automatic]

libxcomposite1/stable,now 1:0.4.6-1 armhf [installed,automatic]

libxcursor-dev/stable 1:1.2.3-1 arm64

libxcursor-dev/stable 1:1.2.3-1 armhf

libxcursor1/stable,now 1:1.2.3-1 arm64 [installed,automatic]

libxcursor1/stable,now 1:1.2.3-1 armhf [installed,automatic]

libxdamage-dev/stable 1:1.1.6-1+b2 arm64

libxdamage-dev/stable 1:1.1.6-1+b2 armhf

libxdamage1/stable,now 1:1.1.6-1+b2 arm64 [installed,automatic]

libxdamage1/stable,now 1:1.1.6-1+b2 armhf [installed,automatic]

libxdmcp-dev/stable,now 1:1.1.5-1 arm64 [installed,automatic]

libxdmcp-dev/stable 1:1.1.5-1 armhf

libxext-dev/stable,now 2:1.3.4-1+b3 arm64 [installed,automatic]

libxext-dev/stable 2:1.3.4-1+b3 armhf

libxext6/stable,now 2:1.3.4-1+b3 arm64 [installed,automatic]

libxext6/stable,now 2:1.3.4-1+b3 armhf [installed,automatic]

libxfixes-dev/stable 1:6.0.0-2+b4 arm64

libxfixes-dev/stable 1:6.0.0-2+b4 armhf

libxfixes3/stable,now 1:6.0.0-2+b4 arm64 [installed,automatic]

libxfixes3/stable,now 1:6.0.0-2+b4 armhf [installed,automatic]

libxft-dev/stable 2.3.6-1+b4 arm64

libxft-dev/stable 2.3.6-1+b4 armhf

libxft2/stable,now 2.3.6-1+b4 arm64 [installed,automatic]

libxft2/stable 2.3.6-1+b4 armhf

libxi-dev/stable 2:1.8.2-1 arm64

libxi-dev/stable 2:1.8.2-1 armhf

libxi6/stable,now 2:1.8.2-1 arm64 [installed,automatic]

libxi6/stable,now 2:1.8.2-1 armhf [installed,automatic]

libxinerama-dev/stable 2:1.1.4-3+b4 arm64

libxinerama-dev/stable 2:1.1.4-3+b4 armhf

libxinerama1/stable,now 2:1.1.4-3+b4 arm64 [installed,automatic]

libxinerama1/stable,now 2:1.1.4-3+b4 armhf [installed,automatic]

libxkbcommon-dev/stable 1.7.0-2 arm64

libxkbcommon-dev/stable 1.7.0-2 armhf

libxkbcommon0/stable,now 1.7.0-2 arm64 [installed,automatic]

libxkbcommon0/stable,now 1.7.0-2 armhf [installed,automatic]

libxml2/stable,now 2.12.7+dfsg+really2.9.14-2.1+deb13u2 arm64 [installed,automatic]
libxml2/stable-security 2.12.7+dfsg+really2.9.14-2.1+deb13u1 arm64

libxml2/stable,now 2.12.7+dfsg+really2.9.14-2.1+deb13u2 armhf [installed,automatic]
libxml2/stable-security 2.12.7+dfsg+really2.9.14-2.1+deb13u1 armhf

libxrandr-dev/stable 2:1.5.4-1+b3 arm64

libxrandr-dev/stable 2:1.5.4-1+b3 armhf

libxrandr2/stable,now 2:1.5.4-1+b3 arm64 [installed,automatic]

libxrandr2/stable,now 2:1.5.4-1+b3 armhf [installed,automatic]

libxrender-dev/stable 1:0.9.12-1 arm64

libxrender-dev/stable 1:0.9.12-1 armhf

libxrender1/stable,now 1:0.9.12-1 arm64 [installed,automatic]

libxrender1/stable,now 1:0.9.12-1 armhf [installed,automatic]

libxtables12/stable,now 1.8.11-2 arm64 [installed]

libxtables12/stable 1.8.11-2 armhf

make/stable,now 4.4.1-2 arm64 [installed,automatic]

make/stable 4.4.1-2 armhf

netbase/stable,stable,now 6.5 all [installed]

netplan.io/now 1.1.2-7+rpt1 arm64 [installed,local]
netplan.io/stable 1.1.2-7 arm64

netplan.io/stable 1.1.2-7 armhf

network-manager/now 1.52.1-1+rpt4 arm64 [installed,local]
network-manager/stable 1.52.1-1 arm64

network-manager/stable 1.52.1-1 armhf

pango1.0-tools/stable 1.56.3-1 arm64

pango1.0-tools/stable 1.56.3-1 armhf

pkg-config/stable,now 1.8.1-4 arm64 [installed]

pkg-config/stable 1.8.1-4 armhf

pkgconf-bin/stable,now 1.8.1-4 arm64 [installed,automatic]

pkgconf-bin/stable 1.8.1-4 armhf

pkgconf/stable,now 1.8.1-4 arm64 [installed,automatic]

pkgconf/stable 1.8.1-4 armhf

procps/stable,now 2:4.0.4-9 arm64 [installed]

procps/stable 2:4.0.4-9 armhf

runit-helper/stable,stable,now 2.16.4 all [installed,automatic]

shared-mime-info/stable,now 2.4-5+b2 arm64 [installed,automatic]

shared-mime-info/stable 2.4-5+b2 armhf

util-linux/stable,now 2.41-5 arm64 [installed]

util-linux/stable 2.41-5 armhf

uuid-dev/stable,now 2.41-5 arm64 [installed,automatic]

uuid-dev/stable 2.41-5 armhf

wayland-protocols/stable,stable 1.44-1 all

x11proto-dev/stable,stable,now 2024.1-1 all [installed,automatic]

xkb-data/stable,stable,now 2.42-1 all [installed,automatic]

xorg-sgml-doctools/stable,stable,now 1:1.11-1.1 all [installed,automatic]

xtrans-dev/stable,stable,now 1.4.0-1 all [installed,automatic]

zlib1g-dev/stable,now 1:1.3.dfsg+really1.3.1-1+b1 arm64 [installed,automatic]

zlib1g-dev/stable 1:1.3.dfsg+really1.3.1-1+b1 armhf

zlib1g/stable,now 1:1.3.dfsg+really1.3.1-1+b1 arm64 [installed]

zlib1g/stable,now 1:1.3.dfsg+really1.3.1-1+b1 armhf [installed,automatic]

NOTE: This is only a simulation!
      apt-get needs root privileges for real execution.
      Keep also in mind that locking is deactivated,
      so don't depend on the relevance to the real current situation!
Reading package lists...
Building dependency tree...
Reading state information...
Package debconf-2.0 is a virtual package provided by:
  debconf 1.5.91
  cdebconf 0.280

Package gsettings-backend is a virtual package provided by:
  xfconf-gsettings-backend 4.20.0-1
  dconf-gsettings-backend 0.40.0-5

Package dbus-system-bus is a virtual package provided by:
  dbus-broker:armhf 37-2
  dbus:armhf 1.16.2-2 (= 1.16.2-2)
  dbus-broker 37-2
  dbus 1.16.2-2 (= 1.16.2-2)

E: Package 'gsettings-backend' has no installation candidate
E: Package 'gsettings-backend' has no installation candidate
E: Package 'dbus-system-bus' has no installation candidate
E: Package 'dbus-system-bus' has no installation candidate
E: Package 'debconf-2.0' has no installation candidate
E: Package 'gsettings-backend' has no installation candidate
E: Package 'gsettings-backend' has no installation candidate
E: Package 'gsettings-backend' has no installation candidate
E: Package 'gsettings-backend' has no installation candidate
E: Package 'gsettings-backend' has no installation candidate
E: Package 'gsettings-backend' has no installation candidate
http://deb.debian.org/debian-security trixie-security $(COMPONENT) deb all
http://deb.debian.org/debian-security trixie-security $(COMPONENT) deb arm64
http://deb.debian.org/debian-security trixie-security $(COMPONENT) deb armhf
http://deb.debian.org/debian-security trixie-security contrib deb $(ARCHITECTURE)
http://deb.debian.org/debian-security trixie-security contrib deb all
http://deb.debian.org/debian-security trixie-security contrib deb arm64
http://deb.debian.org/debian-security trixie-security contrib deb armhf
http://deb.debian.org/debian-security trixie-security main deb $(ARCHITECTURE)
http://deb.debian.org/debian-security trixie-security main deb all
http://deb.debian.org/debian-security trixie-security main deb arm64
http://deb.debian.org/debian-security trixie-security main deb armhf
http://deb.debian.org/debian-security trixie-security non-free deb $(ARCHITECTURE)
http://deb.debian.org/debian-security trixie-security non-free deb all
http://deb.debian.org/debian-security trixie-security non-free deb arm64
http://deb.debian.org/debian-security trixie-security non-free deb armhf
http://deb.debian.org/debian-security trixie-security non-free-firmware deb $(ARCHITECTURE)
http://deb.debian.org/debian-security trixie-security non-free-firmware deb all
http://deb.debian.org/debian-security trixie-security non-free-firmware deb arm64
http://deb.debian.org/debian-security trixie-security non-free-firmware deb armhf
http://deb.debian.org/debian trixie $(COMPONENT) deb all
http://deb.debian.org/debian trixie $(COMPONENT) deb arm64
http://deb.debian.org/debian trixie $(COMPONENT) deb armhf
http://deb.debian.org/debian trixie contrib deb $(ARCHITECTURE)
http://deb.debian.org/debian trixie contrib deb all
http://deb.debian.org/debian trixie contrib deb arm64
http://deb.debian.org/debian trixie contrib deb armhf
http://deb.debian.org/debian trixie main deb $(ARCHITECTURE)
http://deb.debian.org/debian trixie main deb all
http://deb.debian.org/debian trixie main deb arm64
http://deb.debian.org/debian trixie main deb armhf
http://deb.debian.org/debian trixie non-free deb $(ARCHITECTURE)
http://deb.debian.org/debian trixie non-free deb all
http://deb.debian.org/debian trixie non-free deb arm64
http://deb.debian.org/debian trixie non-free deb armhf
http://deb.debian.org/debian trixie non-free-firmware deb $(ARCHITECTURE)
http://deb.debian.org/debian trixie non-free-firmware deb all
http://deb.debian.org/debian trixie non-free-firmware deb arm64
http://deb.debian.org/debian trixie non-free-firmware deb armhf
http://deb.debian.org/debian trixie-updates $(COMPONENT) deb all
http://deb.debian.org/debian trixie-updates $(COMPONENT) deb arm64
http://deb.debian.org/debian trixie-updates $(COMPONENT) deb armhf
http://deb.debian.org/debian trixie-updates contrib deb $(ARCHITECTURE)
http://deb.debian.org/debian trixie-updates contrib deb all
http://deb.debian.org/debian trixie-updates contrib deb arm64
http://deb.debian.org/debian trixie-updates contrib deb armhf
http://deb.debian.org/debian trixie-updates main deb $(ARCHITECTURE)
http://deb.debian.org/debian trixie-updates main deb all
http://deb.debian.org/debian trixie-updates main deb arm64
http://deb.debian.org/debian trixie-updates main deb armhf
http://deb.debian.org/debian trixie-updates non-free deb $(ARCHITECTURE)
http://deb.debian.org/debian trixie-updates non-free deb all
http://deb.debian.org/debian trixie-updates non-free deb arm64
http://deb.debian.org/debian trixie-updates non-free deb armhf
http://deb.debian.org/debian trixie-updates non-free-firmware deb $(ARCHITECTURE)
http://deb.debian.org/debian trixie-updates non-free-firmware deb all
http://deb.debian.org/debian trixie-updates non-free-firmware deb arm64
http://deb.debian.org/debian trixie-updates non-free-firmware deb armhf
https://Pi-Apps-Coders.github.io/box64-debs/debian ./ $(COMPONENT) deb $(ARCHITECTURE)
https://Pi-Apps-Coders.github.io/box64-debs/debian ./ $(COMPONENT) deb all
https://Pi-Apps-Coders.github.io/box64-debs/debian ./ $(COMPONENT) deb arm64
https://Pi-Apps-Coders.github.io/box64-debs/debian ./ $(COMPONENT) deb armhf
https://Pi-Apps-Coders.github.io/box86-debs/debian ./ $(COMPONENT) deb $(ARCHITECTURE)
https://Pi-Apps-Coders.github.io/box86-debs/debian ./ $(COMPONENT) deb all
https://Pi-Apps-Coders.github.io/box86-debs/debian ./ $(COMPONENT) deb arm64
https://Pi-Apps-Coders.github.io/box86-debs/debian ./ $(COMPONENT) deb armhf
foreign architectures: armhf
