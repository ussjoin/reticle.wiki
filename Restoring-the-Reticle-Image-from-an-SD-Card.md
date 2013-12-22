Note: this is how to do it from a *nix-like system (Linux or OSX).

1. Grab the .tgz image from <https://github.com/ussjoin/reticle/releases>.
2. tar -xzf the-image.img.tgz (replace with the name of the file you downloaded)
3. Now you have a .img file.
4. Find the /dev/whatever path for your SD card. If you're on OSX, the path will look like /dev/disk4---but you should instead use /dev/rdisk4 (add an r before disk).
5. dd if=the-image.img of=/dev/disk4 bs=64m (replace paths with the name of the .img file you have, and the path to your SD card)
6. Wait. A very long time (usually around an hour).
7. When the command completes, safely eject the card (using whatever your system uses) and stick it back in the F-BOMB.
8. Reboot!