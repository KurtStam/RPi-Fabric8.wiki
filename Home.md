Welcome to the RPi-Fabric8 wiki!

These are more notes then instructions until I get it all worked out.

### Flashing the base Hypriot image.

Instructions specific to MacOS.

1. Insert the memory card in the card reader. 
2. Unmount the card (using the du utility)
3. sudo dd bs=1m if=hypriot-rpi-20151103-224349.img of=/dev/disk2
4. wait .. this may take 15 minutes or so.

### Bringing up the RPi.

1. Insert the MicroSD card in the RPi and power it up.
2. Figure out the IP address it gets assigned, either by hooking up a keyboard and monitor, or by using _nmap_.
3. Login as root/hypriot
4. Run
    apt-get update
    apt-get upgrade
    apt-get install gcc
    apt-get install make

5. Install Go
    git clone https://go.googlesource.com/go
    cd go
    git fetch --all
    git checkout go1.4.3
    cd src
    ./all.bash