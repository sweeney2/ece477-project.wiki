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
 * Modify `/etc/default/nodm'
 * Create `~/.xsession` with executable permissions
12. You're done!