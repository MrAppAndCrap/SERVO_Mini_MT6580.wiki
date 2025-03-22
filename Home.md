🐧 Rooting MediaTek MT6580 on Linux (Ubuntu)
===========================================

What You'll Need:
-----------------
- Ubuntu (20.04+ recommended)
- Your MT6580 device (e.g., SERVO)
- USB cable
- USB VCOM drivers
- Python 3.10+
- mtkclient tool
- Magisk Manager APK

Step 1: Set Up the Tools
-------------------------

1. Install dependencies:
    sudo apt update
    sudo apt install git python3 python3-pip python3-venv libusb-1.0-0-dev

2. Clone and set up mtkclient:
    git clone https://github.com/bkerler/mtkclient.git
    cd mtkclient
    python3 -m pip install -r requirements.txt

3. Add udev rules (to avoid sudo and fix permissions):
    echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", MODE="0666"' | sudo tee /etc/udev/rules.d/80-mtk.rules
    sudo udevadm control --reload
    sudo udevadm trigger

Then reboot:
    sudo reboot

Step 2: Connect Your Phone in Preloader (BROM) Mode
----------------------------------------------------
1. Power off your phone completely
2. Plug it in while holding Volume Up or Down (depends on device)
3. Your device should connect in bootrom mode

Step 3: Unlock Bootloader & Wipe
--------------------------------
python3 mtk e metadata,userdata,md_udc
python3 mtk da seccfg unlock

Step 4: Dump the Stock Boot Image
---------------------------------
python3 mtk r boot boot.img

Step 5: Patch boot.img Using Magisk
-----------------------------------
A. Transfer to Phone:
    adb push boot.img /sdcard/

B. On the phone:
1. Install the latest Magisk APK from:
   https://github.com/topjohnwu/Magisk

2. Open Magisk > Tap Install > Select and Patch a File
3. Select boot.img and wait for patching
4. The result: magisk_patched.img in /sdcard/Download

C. Pull the patched file back to PC:
    adb pull /sdcard/Download/magisk_patched.img

Step 6: Flash the Patched Boot Image
------------------------------------
python3 mtk w boot magisk_patched.img

Step 7: Reboot and Verify Root
------------------------------
adb reboot

Then install Root Checker from Play Store or open Magisk to confirm.

Extras & Tips
-------------
- Backup stock images: python3 mtk r recovery recovery.img
- Want TWRP too? Ask ChatGPT!
- If you soft-brick, you can reflash stock images using mtkclient.

❤️ Root safely, and enjoy the power of root access on your MT6580 device!
