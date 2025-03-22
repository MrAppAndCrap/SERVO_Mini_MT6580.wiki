Welcome to the SERVO_Mini_MT6580 detailed guide!

🐧 Rooting MediaTek MT6580 on Linux (Ubuntu)
🧰 What You'll Need
🖥️ Ubuntu (20.04+ recommended)

📱 Your MT6580 device (e.g., SERVO)

🔌 USB cable

💾 USB VCOM drivers

🐍 Python 3.10+

🧰 mtkclient tool

🔐 Magisk Manager APK

A cat beside you for moral support 🐈

📦 Step 1: Set Up the Tools
1. Install dependencies:
Open Terminal:

bash
Copy
Edit
sudo apt update
sudo apt install git python3 python3-pip python3-venv libusb-1.0-0-dev
2. Clone and set up mtkclient:
bash
Copy
Edit
git clone https://github.com/bkerler/mtkclient.git
cd mtkclient
python3 -m pip install -r requirements.txt
📝 Optional but recommended: use a Python virtual environment.

3. Add udev rules (to avoid sudo and fix permissions):
bash
Copy
Edit
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", MODE="0666"' | sudo tee /etc/udev/rules.d/80-mtk.rules
sudo udevadm control --reload
sudo udevadm trigger
Then reboot:

bash
Copy
Edit
sudo reboot
🔌 Step 2: Connect Your Phone in Preloader (BROM) Mode
Power off your phone completely

Plug it in while holding Volume Up or Down (depends on device)

If drivers are working, your device should connect in bootrom mode

🔓 Step 3: Unlock Bootloader & Wipe
In your mtkclient folder, run:

bash
Copy
Edit
python3 mtk e metadata,userdata,md_udc
python3 mtk da seccfg unlock
This will factory reset your device and unlock the bootloader.

💾 Step 4: Dump the Stock Boot Image
Still in BROM mode:

bash
Copy
Edit
python3 mtk r boot boot.img
You’ll now have boot.img in your current folder.

🧙 Step 5: Patch boot.img Using Magisk
A. Transfer to Phone:
bash
Copy
Edit
adb push boot.img /sdcard/
B. On the phone:
Install the latest Magisk APK from https://github.com/topjohnwu/Magisk

Open Magisk > Tap Install > Select and Patch a File

Select boot.img and wait for patching

The result: magisk_patched.img in /sdcard/Download

C. Pull the patched file back to PC:
bash
Copy
Edit
adb pull /sdcard/Download/magisk_patched.img
🔁 Step 6: Flash the Patched Boot Image
Boot back into preloader (BROM) mode, then:

bash
Copy
Edit
python3 mtk w boot magisk_patched.img
✅ Step 7: Reboot and Verify Root
Once flashed:

bash
Copy
Edit
adb reboot
Install Root Checker from the Play Store, or just open Magisk — it should say “Installed.”

💡 Extras & Tips
Backup stock images: Use python3 mtk r recovery recovery.img etc.

Want TWRP too? Let me know, and I’ll help find or build one for your MT6580.

If you soft-brick, don't panic — you can flash stock images back via mtkclient.


