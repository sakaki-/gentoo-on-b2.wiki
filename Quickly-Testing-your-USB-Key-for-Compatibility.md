Use the provided `blinktest` image to quickly test if your USB key will work with the B2's U-Boot

## Introduction

Unfortunately, not all USB keys work well with U-Boot (and this is not just a B2 issue: see [this thread](http://forum.doozan.com/read.php?2,1915,page=1), for example). If you have a SanDisk or Lexar key you should be fine, but if you have a different brand, it can be frustrating to wait 20 minutes to write the main Gentoo image, only to find you can't boot it.

To get around this, I have provided a small test image with this release, which can be quickly downloaded and written to your key. You can then try to boot your B2 with it: you will be able to tell from the blinking of the front LED whether or not the process has worked (and thus, whether or not your key is compatible).

Running this test does not harm any software or data you have installed on the B2's main hard drive.

> For avoidance of doubt: this image contains B2-specific code and, as such, will _not_ work on the Excito B3.

## Downloading and Writing the Test Image

On your Linux box, issue:
```
# wget -c https://github.com/sakaki-/gentoo-on-b2/releases/download/1.2.0/blinktestimg.xz
# wget -c https://github.com/sakaki-/gentoo-on-b2/releases/download/1.2.0/blinktestimg.xz.asc
```
to fetch the compressed disk image file (it is only 3.2MiB) and its signature.

Next, if you like, verify the image using `gpg` (this step is optional):
```
# gpg --keyserver pool.sks-keyservers.net --recv-key DDE76CEA
# gpg --verify blinktestimg.xz.asc blinktestimg.xz
```
Assuming that reports 'Good signature', you can proceed.

Next, insert (into your Linux box) the USB key on which you want to install the image, and determine its device path (this will be something like `/dev/sdb`, `/dev/sdc` etc.; the actual path will depend on your system, you can use the `lsblk` tool to help you). Unmount any existing partitions of the USB key that may have automounted (using `umount`). Then issue:

> **Warning** - this will *destroy* all existing data on the target drive, so please double-check that you have the path correct!

```
# xzcat blinktestimg.xz > /dev/sdX && sync && echo 'All done!'
```
Substitute the actual USB key device path, for example `/dev/sdc`, for `/dev/sdX` in the above command. Make sure to reference the device, **not** a partition within it (so e.g., `/dev/sdc` and not `/dev/sdc1`; `/dev/sdd` and not `/dev/sdd1` etc.)

The write should complete very quickly (certainly less than 30 seconds or so). Remove the USB key from your PC once you see the text `All done!` printed out. You're now ready to try booting the test image!

## Booting the Test Image!

Begin with your B2 powered off and the power cable removed. Insert the USB key into either of the USB slots on the back of the B2, and make sure the other USB slot is unoccupied. Then, *while holding down the button on the back of the B2*, apply power (insert the power cable). After five seconds or so, release the button. If all is well, the B2 should boot the kernel off of the USB key (rather than the internal drive), and then run [this simple init](https://github.com/sakaki-/gentoo-on-b2/blob/master/utils/b2_blinktest_init) from the enclosed initramfs. If your key is compatible, this process should complete within 20 seconds or so from power on.

If, 20 seconds after powering up, you see the B2's front LED displaying the following sequence:

1. lit (solid on) for 2 seconds; then
1. rapidly blinking (5Hz or so) for 2 seconds; then
1. _repeats from step 1, above_

then congratulations, your key (provided it has sufficient capacity, >= 8GB) will work with the real image. [[Click here|https://github.com/sakaki-/gentoo-on-b2]] to return to the main page now, and try it out.

If, however, you simply see the front LED continue to blink at a continuous rate, then the image has **not** loaded successfully. Remove the power cable from the B2, and try the process one more time (i.e., re-apply power with the rear button pressed). If you still do not see the solid/blink/solid/blink... pattern 20 seconds after boot, your USB key will not work, and you should try another one.

> NB, this issue stems from a problem with **U-Boot's** USB driver software, not that of Linux. As such, even if your USB key turns out to be unsuitable for _booting_ the image, it should still be perfectly fine to use for data storage on the B2, once you have managed to get Linux running.

Most USB keys by SanDisk (such as any of the Cruzer models) and Lexar seem to work reliably with U-Boot on the B2.