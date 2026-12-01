# Kria-gradient-estimation

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Setting up Kria AMD KV260](#setting-up-kria-amd-kv260)
  - [Set up SD Card image](#set-up-sd-card-image)
  - [Boot Kria board](#boot-kria-board)
  - [Setup Kria firmware](#setup-kria-firmware)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

> Achtung! 
> Always run the shutdown command to safely power off the AMD Kria board.

## Setting up Kria AMD KV260

> Following boot instruction from [website](https://xilinx.github.io/kria-apps-docs/kv260/2022.1/linux_boot/ubuntu_22_04/build/html/docs/intro.html)

### Set up SD Card image

Install the latest image from the official website. Please note which image you are installing - whether server/desktop.
Make sure to download the [22.04 LTS Desktop image](https://ubuntu.com/download/amd#kria-k26:~:text=Ubuntu%20Desktop%2022.04%20LTS), as the same works on AMD Kria with pre-loaded applications.

Next download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) and flash the SD card. After installation, since we are installing a custom image (outside Raspeberry Pi ecosystem), go to `OS/Use custom` and select the image file that you have downloaded to flash.

![alt text](media/image.png)

Go to storage tab, and select storage device. In the writing section, review the summary and begin writing process. Eject the storage device safely from the PC.

### Boot Kria board

Go ahead and directly boot up the Kria board with the newly flashed SD card image. You should be greeted with a Login page. The default credentials are as follows - 

```
username - ubuntu
password - ubuntu
```

You will be asked to change this password after your first login.

## Resources

1. [Setting up Kria KV260 (Official AMD guide)](https://xilinx.github.io/kria-apps-docs/kv260/2022.1/linux_boot/ubuntu_22_04/build/html/docs/intro.html)
2. [Setting up KV260-smartcam om Kria (Official AMD guide)](https://xilinx.github.io/kria-apps-docs/kv260/2022.1/build/html/docs/smartcamera/smartcamera_landing.html)