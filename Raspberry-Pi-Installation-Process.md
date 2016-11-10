## Raspbian Jessie Lite

1. Flash [Raspbian Lite](https://www.raspberrypi.org/downloads/raspbian/) to SD. (`Jessie 2016-05-27` is in use and can be downloaded [here](http://director.downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2016-05-31/2016-05-27-raspbian-jessie-lite.zip))
2. Change default password for user `pi`
3. `# apt-get update`, then `# apt-get upgrade`
4. Configure keyboard, locale, and timezone:
 * `# dpkg-reconfigure keyboard-configuration`
 * `# dpkg-reconfigure locales`
 * `# dpkg-reconfigure tzdata`
5. Install packages:
 * `# apt-get install vim`
 * `# apt-get install git`
 * `# apt-get install fbi`
 * `# apt-get install xorg`
 * `# apt-get install libsdl2-dev`
 * `# apt-get install libsdl2-ttf-dev`
 * `# apt-get install libpython3-stdlib`
 * `# apt-get install python3-pip`
 * `# apt-get install evilwm`
 * `# apt-get install nodm`
6. Pull repository code: `$ git clone https://github.com/sweeney2/ece477-project.git`
7. Setup Vim:
 1. `$ git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim`
 2. Download `.vimrc`: `$ curl -L "https://bit.ly/js_vimrc" -o ~/.vimrc`
 3. Open Vim and `:VundleInstall`
8. Setup silent boot:
 * Modify `/boot/cmdline.txt' as suggested in the top answer [here](http://raspberrypi.stackexchange.com/questions/36657/hide-complete-boot-message-from-rpi-booting)
9. Setup splash screen:
 * Follow directions [here](http://www.raspberry-projects.com/pi/pi-operating-systems/raspbian/custom-boot-up-screen).
10. Create `magic.py` symlink:
 1. `$ cd /usr/local/sbin`
 2. `# ln -s /home/pi/ece477-project/rpi-display/magic.py magic`
11. Setup display:
 * Disable X from creating media directories: `# vim /etc/xdg/user-dirs.conf`
 * Modify `/etc/default/nodm`
 * Create `~/.xsession` with executable permissions
12. You're done!

## Arch Linux ARM

1. Follow [these directions](https://archlinuxarm.org/platforms/armv6/raspberry-pi) to get Arch Linux ARM onto the SD card. Note: `sync` takes a few minutes. (click [here](http://os.archlinuxarm.org/os/ArchLinuxARM-rpi-latest.tar.gz) to download)
1. Change default passwords
 * Default user (**alarm**): default password is `alarm`
 * Root user: default password is 'root'
1. Full upgrade: `# pacman -Syyu`
1. Install packages with pacman:
 * `sudo` (add `alarm` as a user through `visudo`)
 * `vim`
 * `git`
 * `python3`
 * `python3-pip`
 * `xorg-server` (select `evdev` driver)
 * `xf86-video-fbdev`
 * `sdl2` + `sdl2_ttf`
 * `fbida`
 * `nodm` + `ratpoison`
 * `xterm`
 * `base-devel`
 * `mkinitcpio`
1. Install **[pysdl2](http://pysdl2.readthedocs.io/en/rel_0_9_5/)**: `# pip install pysdl2`
1. Configure ratpoison:
 * Create `~/.ratpoisonrc` with contents:

    ```
    startup_message off
    ```

1. Configure nodm:
 * Modify `/etc/nodm.conf` as explained in [this page](https://wiki.archlinux.org/index.php/Nodm)
 * Create `~/.xinitrc` with contents:

    ```sh
    #!/bin/sh
    
    exec ratpoison
    ```

 * Enable nodm: `# systemctl enable nodm.service`
1. Configure silent boot
 * Add the following items to `/boot/cmdline.txt` (all on one line):

    ```
    console=tty3
    loglevel=3
    vt.global_cursor_default=0
    logo.nologo
    ```

 * Add the following line to the end of `/boot/config.txt':

    ```
    disable_splash=1
    ```

1. Configure splash screen
 * Install **[Plymouth](https://wiki.archlinux.org/index.php/plymouth)**:

    ```
    $ git clone https://aur.archlinux.org/plymouth.git
    $ cd plymouth
    $ makepkg -Acs
    # pacman -U plymouth-0.9.2-12-armv6h.pkg.tar.xz
    ```

1. Configure mkinitcpio
 * ...