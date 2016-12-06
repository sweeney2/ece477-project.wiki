These instructions describe the steps required to configure a Raspberry Pi Model B+ to automatically boot into the Magic Mirror application.

### Contents
 * [Flash Arch Linux ARM to MicroSD](#flash-arch-linux-arm-to-microsd)
 * [Change default passwords](#change-default-passwords)
 * [Install packages](#install-packages)
 * [Configure ratpoison](#configure-ratpoison)
 * [Configure nodm](#configure-nodm)
 * [Enable silent boot](#enable-silent-boot)
 * [Clone project code](#clone-project-code)
 * [Set screen rotation](#set-screen-rotation)
 * [Enable camera](#enable-camera)
 * [Enable I2C](#enable-i2c)


### Flash Arch Linux ARM to MicroSD
 * Follow [these directions](https://archlinuxarm.org/platforms/armv6/raspberry-pi) to get Arch Linux ARM onto the SD card. `sync` may take several minutes.

[Download Arch Linux ARM for RPi Model B+](http://os.archlinuxarm.org/os/ArchLinuxARM-rpi-latest.tar.gz)

### Change default passwords
 * Default user (alarm): default password is `alarm`
 * Root user: default password is 'root'

### Install packages

First, perform a full system upgrade:
 * `# pacman -Syyu`

Install the following packages with **[pacman](https://wiki.archlinux.org/index.php/pacman)**:
 * `sudo` (add `alarm` as a user through `visudo` with `NOPASSWD` tag)
 * `vim`
 * `git`
 * `python3`
 * `python3-pip`
 * `xorg-server` (select `evdev` driver)
 * `xf86-video-fbdev`
 * `sdl2` + `sdl2_ttf`
 * `nodm` + `ratpoison`
 * `xterm`
 * `rsync`
 * `i2c-tools`

Install the following packages with **pip**:
 * `pysdl2`

### Configure ratpoison
 * Create `~/.ratpoisonrc` with contents:

    ```
    startup_message off
    ```


### Configure nodm
 * Modify `/etc/nodm.conf` as explained [here](https://wiki.archlinux.org/index.php/Nodm)
 * Create `~/.xinitrc` with contents:

    ```sh
    #!/bin/sh
    
    ratpoison &
    exec xterm
    ```

 * Enable nodm: `# systemctl enable nodm.service`

### Enable silent boot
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


### Clone project code
 * `$ git clone https://github.com/sweeney2/ece477-project.git`
 * Modify `~/.xinitrc` so that it matches:

    ```sh
    #!/bin/sh
    
    ratpoison &
    cd /home/alarm/ece477-project/rpi-display &&
    exec python magic.py
    ```


### Set screen rotation
 * Add the following line to the end of `/boot/config.txt`:

    ```
    display_rotate=1
    ```

### Enable camera
 * Add/modify the following lines in `/boot/config.txt`:

    ```
    gpu_mem=128
    start_file=start_x.elf
    fixup_file=fixup_x.dat
    disable_camera_led=1
    ```

 * Add the following line to `/etc/profile`:

    ```bash
    PATH="$PATH:/opt/vc/bin"
    ````

 * Now you can run `$ raspistill -o <filename>` to capture an image

### Enable I2C
 * Follow [these instructions](https://wiki.archlinux.org/index.php/Raspberry_Pi#I2C).
 * Then follow [these instructions](https://archlinuxarm.org/forum/viewtopic.php?f=31&t=8330#p44652).
 * To test, run `# i2cdetect -y 1`
