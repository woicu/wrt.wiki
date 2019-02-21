# How to install via TFTP 

Original instructions can be found on the [forum](https://forum.openwrt.org/t/tp-link-mr3020-v3-build-problems/10273/77) and [git](https://git.openwrt.org/?p=openwrt/openwrt.git;a=commit;h=6bbb2202551be394fead2efd99eb946f846fc63d). V3 can only be flashed using tftp recovery mode in U-Boot.

1. [Download](http://downloads.openwrt.org/snapshots/targets/ramips/mt76x8/openwrt-ramips-mt76x8-tplink_tl-mr3020-v3-squashfs-tftp-recovery.bin) the prebuilt snapshot [image](https://openwrt.org/toh/tp-link/tl-mr3020_v3). Rename it to **tp_recovery.bin**.

2. Download the latest portable version of [tfpd](http://tftpd32.jounin.net/tftpd32_download.html).

3. Create the folder C:/MR3020. Extract here tftp.zip and copy tp_recovery.bin to it.

4. Configure the IP of the PC's network adapter to 192.168.0.225/24. Run tftpd.exe from C:/MR3020 and make sure to have selected the above IP for Server interfaces.

5. Plug the router's LAN cable into the PC without powering it on (i.e. the router).

6. **Hold** the reset button, power on the router and keep holding the RESET button for about 6-7 seconds until tp_recovery.bin has been copied across (the device will download the file, write it to flash and then reboot). Once the copy window disappears release the button. Change the network adapter's configuration back in order to automatically obtain an IP address.

7. If everything goes well your should be able to ssh into 192.168.1.1 to check that it is functioning properly.