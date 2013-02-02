<p> </p>
<table width="100%">
    <tr>
        <td><img src="images/icons/home.png" align="absmiddle" alt="Home"><a href="Home" title="Home"><strong>  Home</strong>
</a></td>
        <td><img src="images/icons/news.png" align="absmiddle" alt="News"><a href="News" title="News"><strong>  News</strong>
</a></td>
        <td><img src="images/icons/screenshots.png" align="absmiddle" alt="Screenshots"><a href="Screenshots" title="Screenshots"><strong>  Screenshots</strong>
</a></td>
        <td><img src="images/icons/downloads.png" align="absmiddle" alt="Downloads"><a href="Downloads" title="Downloads"><strong>  Downloads</strong>
</a></td>
        <td><img src="images/icons/documentation.png" align="absmiddle" alt="Documentation"><a href="Documentation" title="Documentation"><strong>  Documentation</strong>
</a></td>
        <td><img src="images/icons/community.png" align="absmiddle" alt="Community"><a href="Community" title="Community"><strong>  Community</strong>
</a></td>
        <td><img src="images/icons/get-involved.png" align="absmiddle" alt="Get-Involved"><a href="Get-Involved" title="Get Involved"><strong>  Get Involved</strong>
</a></td>
    </tr>
</table>

* Installation/Deinstallation
<ul>
    <li><a href="#Dependencies">Dependencies</a></li>
    <li><a href="#InstallFvwm">Step 1: Installing Fvwm</a></li>
    <li><a href="#InstallOthers">Step 2: Installing Others</a></li>
    <li><a href="#InstallFNS">Step 3: Installing Fvwm-Nightshade</a></li>
    <li><a href="#UnInstallFNS">Uninstalling Fvwm-Nightshade</a></li>
    <li><a href="#Tips">Tips</a></li>
</ul>
* [FAQ / Usage](Documentation "FAQ and common usage of Fvwm-Nightshade")
* [Tools](Tools "Used Tools for Fvwm-Nightshade")

***
Fvwm-Nightshade is based on Fvwm but for full functionality you have to install more than Fvwm. Below all dependencies are listed

<h2><a name="Dependencies">Dependencies</a></h2>
We have divided them into 3 groups:

### Required - *absolutely needed for proper work*
*  **Fvwm >= 2.6.6** (compiled with all features. 2.6.6 is the CVS version - status: 10.2012)
*  **python-xdg** (for menu creation with fvwm-menu-desktop)
*  **xterm** (for some functions like displaying man pages, tailing .xsession-errors, …)
*  [**conky**](http://conky.sourceforge.net/) (for clock/date, cpu graph)
*  **xscreensaver** (for locking desk, screensaver)
*  **eterm** (contains Esetroot for displaying wallpaper)
*  **ImageMagick** (needed for thumbnailing, menu icons, …)
*  **librsvg2** (fvwm-menu-desktop need this library to convert svg icons)
*  [**stalonetray**](http://stalonetray.sourceforge.net/) (needed for the Systemtray)
*  **cpufreq** (nedded for the Governor tool to control cpu states)
*  **x11-apps** (A collection of common X Window System applications)
*  **gksu/Beesu** (wrapper around su to let you have a graphic interface)

### Recommended - *important but indispensable to life*
*  **networkmanager-gnome** (to have a network controlling tool resides in the systray)
*  [**wm-icons**](http://wm-icons.sourceforge.net/) (shows special window manager icons in the menu)
*  [**volumeicon**](http://softwarebakery.com/maato/volumeicon.html) (volume control in the systray)
*  **pcmanfm** (fast and lightweight filemanager with automount support)

### Useful - *nice to have*
*  [**fdpowermon**](https://aur.archlinux.org/packages.php?ID=57955) (important for notebooks - simple perl script to show the battery state)
*  **gnome-bluetooth** (shows the bluetooth state in the systray)
*  **pm-utils** (needed for suspend and hibernate)
*  **LxAppearance** (makes it easily possible to change Gtk application styles)
*  **qt-config for qt3/4** (Qt style changer)
*  [**xneurs**](http://en.wikipedia.org/wiki/X_Neural_Switcher) (tool to change all around keyboard like language, layout, etc)

<h2><a name="InstallFvwm">Step 1: Installing Fvwm</a></h2>
First of all you have to install Fvwm. We **strongly recommend** version >= 2.6.6 because the menu creation is fully functional here.

1. Get latest Fvwm
    * from distribution if available (mostly not)
    * from Fvwm homepage
        * open <ftp://ftp.fvwm.org/pub/fvwm/devel/snapshots/> and download latest snapshot (use cvs instead because fvwm-menu-desktop-config.fpl is missing - status: 11.2012)
        * unpack it
        * install tools listed in ["Before you Begin"](http://www.fvwm.org/documentation/dev_cvs.php#before)
    * from Fvwm CVS (recommended)
        * install tools listed in ["Before you Begin"](http://www.fvwm.org/documentation/dev_cvs.php#before)
        * do the [Initial Setup](http://www.fvwm.org/documentation/dev_cvs.php#initial)
        * [Checking Out Source Code:](http://www.fvwm.org/documentation/dev_cvs.php#checkout)

          ```
          $ cvs -d :pserver:anonymous@cvs.fvwm.org:/home/cvs/fvwm checkout fvwm 
          ```
          Password: 'guest'

          ```
          $ cvs -d :pserver:anonymous@cvs.fvwm.org:/home/cvs/fvwm co -r branch-2_6 fvwm
          ```

2. Prepare environment
    * for rpm:
        * follow instructions under <http://www.fvwm.org/documentation/dev_creating_rpms.php> "Before you Begin" and install listed packages (don't forget 'rpm-build' ^^).
        * next step "Where rpms will be created" and create ~/.rpmmacros file with 

          ```
          %_topdir /home/<your_user_home>/redhat
          ```

        * read "Creating binary and source rpm packages" but wait ... 
        
            <table>
                <tr>
                    <td><img src="images/icons/note.png" align="middle" alt="Note" </td>
                    <td><strong>rpm-dist</strong> doesn't work at the moment. You must fix the following:
                        <ul>
                             <li>switch into the extracted fvwm or fvwm-snapshot folder</li>
                             <li>add in configure.ac after line 1766: [TAB]bin/fvwm-menu-desktop-config.fpl</li>
                             <li>rename bin/fvwm-menu-desktop-config.fpl into bin/fvwm-menu-desktop-config.fpl.in</li>
                        </ul></td>
                </tr>
        </table>
    * for deb/Arch:
        * it's mostly easier to do "3. Building the Tree" before installing packages because the absent packages/dev-libs are in braces in the "no" lines at the end of the summary ;)
        * if X11/Intrinsic.h not found while make you need package libXt-dev, too.
        
            <table>
                <tr>
                    <td><img src="images/icons/note.png" align="middle" alt="Note" </td>
                    <td><strong>Arch:</strong> xsltproc is equivalent to libxslt. librplay not available but normally not needed.</td>
                </tr>
        </table>

3. Building the Tree

    ```
    $ utils/configure_dev.sh
    ```
    <table>
        <tr>
            <td><img src="images/icons/note.png" align="middle" alt="Note" </td>
            <td>You can ignore "With GNOME libs support in FvwmGtk? no: Can't find working gnome-config" because Fvwm wants Gtk+ <strong>Version 1</strong> which is obsolete since ages and newer distributions don't has it anymore.
            </td>
        </tr>
    </table>
 
4. Compile Fvwm
    * deb:
        * run

          ```
          $ ./configure --prefix=/usr
          ```
        * create deb package:

          ```
          $ make deb-inplace
          ```
    * rpm:
        * create rpm package:

          ```
          $ make rpm-dist
          ```
    * for Arch:
        * build the package: 

          1.) Create directory where you want to build the package and change to. 
          ```
          $ mkdir -p /home/<your_user_name>/packages/fvwm
          $ cd /home/<your_user_name>/packages/fvwm
          ```
          2.) Generate the following file, named 'PKGBUILD'
          ```
          # Pkgbuild script for Fvwm 2.6.6 cvs

          # Maintainer: Bernhard Popp <fvwmnightshade@gmail.com>
          pkgname=fvwm-cvs
          pkgver=2.6.6
          pkgrel=1
          pkgdesc="A powerful ICCCM2 compliant multiple virtual desktop window manager for X11"
          arch=('i686' 'x86_64')
          url="http://fvwm.org"
          license=('GPL')
          depends=('imlib' 'fribidi' 'perl' 'libstroke' 'libxpm' 'librsvg' 'libxinerama' 'libxcursor' 'libpng')
          makedepends=('cvs' 'gcc' 'make' 'autoconf' 'automake' 'libxslt')
          provides=('fvwm-devel')
          conflicts=('fvwm-devel')
          replaces=('fvwm-devel')
          options=('!emptydirs' '!makeflags')
          cvsroot=":pserver:anonymous@cvs.fvwm.org:/home/cvs/fvwm"
          cvsmod="fvwm"

          build() {
            sudo pacman -U  --asdeps http://arm.konnichi.com/2012/07/01/extra/os/x86_64/pyxdg-0.19-3-any.pkg.tar.xz
            cd $startdir/src
            msg "Connecting to fvwm.org CVS server....please enter 'guest'"
            cvs -d $cvsroot login
            msg "Checking out fvwm"
            cvs -d $cvsroot co -r branch-2_6 $cvsmod
            cd $startdir/src/fvwm
            utils/configure_dev.sh
            ./configure prefix=/usr
            make
          }

          package() {
            cd "$srcdir/fvwm"
            make prefix="$pkgdir/usr" install
          }
          ```
          3.) Now you can run makepkg
          ```
          $ makepkg
          ```

5. Install Fvwm

   To install Fvwm you need root rights!
    * rpm:

        The package is located under /home/[your_user_name]/redhat/RPMS/i386/
          ```
          # rpm -ivh /home/<your_user_name>/redhat/RPMS/i386/fvwm-2.6.x-0.<date>.i386.rpm
          ```
    * deb:

        The package is created one level higher than the fvwm/fvwm-snapshot folder
          ```
          # dpkg -i ../<path_to_fvwm/fvwm-snapshot>/fvwm-2.6.x-0.<date>.i386.deb
          ```
    * Arch:

        The package is created in the previous generated directory. Run
          ```
          # pacman -U fvwm-cvs-2.6.6-1-architecture.pkg.tar.xz
          ```

<h2><a name="InstallOthers">Step 2: Installing Others</a></h2>
It is now time to install the rest of the required packages
* **python-xdg** (normally installed on most systems. Look for 'pyxdg')
* **xterm** (normally installed with xserver but some distributions swapped it out
         in a seperate package)
* **conky**
* **xscreensaver**
<li><strong>eterm</strong> (not in all distributions available. See <a href="#Tips">Tips</a>)</li>
* **ImageMagick**
*  **librsvg2** (fvwm-menu-desktop need this library to convert svg icons)
<li><strong>stalonetray</strong> (not in all distributions available. See <a href="#Tips">Tips</a>)</li>
*  **cpufreq** (nedded for the Governor tool to control cpu states)
*  **x11-apps** (A collection of common X Window System applications)
*  **gksu/Beesu** (wrapper around su to let you have a graphic interface)

If you want some packages from **recommended** and **useful** install them also. If you have problems to get some packages see also <a href="#Tips">Tips</a>

<h2><a name="InstallFNS">Step 3: Installing Fvwm-Nightshade</a></h2>
We are now at that point to install Fvwm-Nightshade. Are you ready? ok, go …

### General

1. download package from [our homepage](http://fvwm-nightshade.github.com/Fvwm-Nightshade/)
2. unpack it and switch into the expanded directory

    <table>
        <tr>
            <td><img src="images/icons/important.png" align="middle" alt="Important" </td>
            <td>Don't use file-roller because the tool cannot handle unix rights in zip files. Use <strong>unzip</strong> instead.</td>
        </tr>
    </table>

3. Fvwm-Nightshade will be installed to /usr/local by default. So root permissions are required. Run

    ```
    $ [sudo] make install
    ```

  If you want to install Fvwm-Nightshade to another directory you can change the prefix:

    ```
    $ [sudo] make prefix=<other_dir> install
    ```

    If Fvwm is installed in another directory then /usr/share/fvwm you have to told make where because there are some scripts which have to be installed into Fvwm.

    ```
    $ [sudo] make fvwm_path=<path_to_fvwm> install
    ```

    <table>
        <tr>
            <td><img src="images/icons/note.png" align="middle" alt="Note" </td>
            <td>You should keep the package you've installed for deinstallation because "make uninstall" must run from there to delete all installed files completely. Sorry for that inconvenience.
            </td>
        </tr>
    </table>

#### Debian Package (.deb)
Run
    ```
    $ [sudo] make deb
    ```

A Debian package is created in the directory above. Install it with the two liner:
    ```
    $ [sudo] dpkg -i fvwm-nightshade-<version>.deb
    $ [sudo] apt-get -f install
    ```

#### Redhat Package (.rpm)
Type in the terminal
    ```
    $ [sudo] make rpm
    ```

A rpm package is created in /home/<your_user_name>/redhat/RPMS/noarch/. Install it with
Fedora/Redhat:
    ```
    $ [sudo] yum --nogpgcheck localinstall /home/<your_user_name>/redhat/RPMS/noarch/fvwm-nightshade_<version>_noarch.rpm
    ```

SuSE:
    ```
    $ [sudo] yast -i /home/<your_user_name>/redhat/RPMS/noarch/fvwm-nightshade_<version>_noarch.rpm
    ```

For others (dependencies must installed before):
    ```
    $ [sudo] rpm -ivh /home/<your_user_name>/redhat/RPMS/noarch/fvwm-nightshade_<version>_noarch.rpm
    ```

#### Arch Package (.pkg.tar.xz)
Type in the terminal
    ```
    $ [sudo] make arch
    ```

The package is created in the directory above. Run as root
    ```
    $ [sudo] pacman -U fvwm-nightshade-<version>-any.pkg.tar.xz
    ```
Now Fvwm-Nightshade is installed. 

#### xinitrc
If you haven't a graphical login manager copy system/.xinitrc into your home directory 
```
$ cp doc/xinitrc-example ~/.xinitrc
```

and start the xserver with
```
$ startx
```

change the base settings and enjoy.

If you have a graphical login manager there's now a new entry "Fvwm-Nightshade" in your sessions dialog.
Login, change the base settings and enjoy.

<h2><a name="UnInstallFNS">Uninstalling Fvwm-Nightshade</a></h2>
To remove Fvwm-Nightshade expect ~/.fvwm-nightshade do the following

### General
Unpack the package you've installed (you know, we've told you that while installing) and switch into the expanded directory.

Run as root

```
$ [sudo] make uninstall
```

If you have installed Fvwm-Nightshade to another directory you have to change the prefix:

```
$ [sudo] make prefix=<other_dir> install
```

Also, if Fvwm is installed in another directory then /usr/share/fvwm you have
to told make where Fvwm is located

```
$ [sudo] make fvwm_path=<path_to_fvwm> uninstall
```

### All others

Use the package manager to uninstall Fvwm-Nightshade.

<h2><a name="Tips">Tips</a></h2>
###How to get the required packages

Some distributions haven't all packages in their main repositories. But you can get them over some other ways.

####OpenSuse
http://software.opensuse.org/search

To install a downloaded package use yast (as root) to solve package dependencies with

```
# yast -i <path_to_rpm_package>
```

####Fedora
https://apps.fedoraproject.org/packages/

To install a downloaded package use yum (as root) to solve package dependencies with

```
# yum --nogpgcheck localinstall <path_to_rpm_package>
```

####Some package search sites
http://pkgs.org

http://rpm.pbone.net/

http://www.rpmseek.com/index.html

https://aur.archlinux.org
    
    