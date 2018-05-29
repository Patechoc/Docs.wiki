> **DISCLAIMER: These are my personal notes for experiments with my own laptop. These instructions could cause data loss, damage to your system, or result in your system becoming unusable. Use at your own risk.**

These are my notes to get Ubuntu working on a Lenovo ThinkPad X1 Carbon (June 2018).

# Laptop Specs

* LENOVO > [Find my product or serial number](https://support.lenovo.com/no/en/solutions/find-product-name) 

```shell
X1 Carbon 5th Gen - Kabylake (Type 20HR, 20HQ) Laptop (ThinkPad)

Serial Number: PF0Y2EMLMachine Type Model: 20HR002MMX
Operating System
Windows 10 (64-bit)
```

* In warranty: `1109 days remaining` >> [**Friday, June 11th 2021**](https://www.google.no/search?ei=_goNW6v4LIae6ATP7pKgAw&q=in++1109+days&oq=in++1109+days&gs_l=psy-ab.3..0i5i30k1l3j0i8i30k1l5.7482.7578.0.8407.3.2.0.0.0.0.252.347.1j0j1.2.0....0...1c.1.64.psy-ab..2.1.251....0.X0XpG0cpOi8)

* Machine Infos:

```shell
Processor: 1x ()
Memory: 1x
Operating System: Windows 10 Pro 64(NO:Norwegian,SV:Swedish,EN:English,DK:Danish,FI:Finnish)
Hard Drive: 1x
Wireless Network: 1x EM7445 LTE-A
Ports: 1x 1 Always On USB 3.0
Camera: 1x 720p HD Camera with MIC
Graphics: 1x
Monitor: 14.0 FHD LED
Included Warranty: 3 Year On-site
```

**User guide**: [https://download.lenovo.com/pccbbs/mobiles_pdf/x1_carbon_5th_ug_en.pdf?linkTrack=PSP:ProductInfo:UserGuide](https://download.lenovo.com/pccbbs/mobiles_pdf/x1_carbon_5th_ug_en.pdf?linkTrack=PSP:ProductInfo:UserGuide)







# Installation Steps

1. [Create a Bootable disk on Windows](https://tutorials.ubuntu.com/tutorial/tutorial-create-a-usb-stick-on-windows#0)
   1. https://rufus.akeo.ie/
   1. https://www.ubuntu.com/download
1. Reboot with your USB plugged in in order to test Ubuntu behaves well with your machine, or find out what doesn't. Real installation starts then!
1. Check if UEFI is used or not. If used, check your EFI settings to **disable `Secure Boot`**. (`BOOT Settings` > ``)
1. Shrink Windows partition
   1. From Windows, open Command Prompt and run `diskmgmt.msc` to start **Disk management** utility.
   1. Windows takes hell of a place, I took all the rest to shrink its partition






# Outstanding Problems

# References

* [Installing Ubuntu alongside Windows 10](https://www.tecmint.com/install-ubuntu-16-04-alongside-with-windows-10-or-8-in-dual-boot/)
* [Closest existing guide found](https://mensfeld.pl/2018/05/lenovo-thinkpad-x1-carbon-6th-gen-2018-ubuntu-18-04-tweaks/) **NOT USED YET**, not experienceing problem with touchPad nor the trackBall when running Ubuntu from the USB stick
* [Nice guide](https://github.com/rcasero/doc/wiki/Ubuntu-linux-on-Dell-XPS-15-(9560)) I used on my previous machine that I keep here as template
* [Older Ubuntu. Same machine but older generation](https://github.com/faf0/thinkpad-scripts): **NOT USED YET!!!** just kept here in case
* [Older Ubuntu. other ThinkPad](https://gist.github.com/okapies/de0d08f9e3c8bcb2b76a33b68f62a48c): **NOT USED YET!!!** just kept here in case
