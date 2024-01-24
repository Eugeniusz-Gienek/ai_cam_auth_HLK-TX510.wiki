# Hardware
1. Requirements:
* HLK-TX510 test suit (HLK-TX510 demo board, HLK-TX510_2.8_KIT_V1.1 - whatever it is called nowadays) - can be bought for example [from manufacturer website](https://www.hlktech.net/index.php?id=1199). Or [here - where I have bought it](https://a.aliexpress.com/_ExcaV17)
* ESP32 (in my case it is ESP32-C3 super mini - pinout [for example here](https://forum.arduino.cc/t/esp32-c3-supermini-pinout/1189850))
* RS232 to TTL Converter Module (like [this](https://www.seeedstudio.com/RS232-to-TTL-Converter-Module-p-1684.html))
* USB to RS232 dongle (for example [Digitus DA-70156](https://www.tme.eu/en/details/da-70156/kable-i-adaptery-komputerowe/digitus/))
* a bunch of wires
* USB-A cable to be cut (with data pins! not only power!)
* USB-A male-to-male dongle
* USB-A port
* USB-C (male) to USB-A (female) dongle
* (optional) passive USB switch
* patience
2. Connect according to schematics:
* HLK-TX510:
  * Bottom right group of pins. Counting from bottom - 4th pin to pin 21, 5th - to pin 20; in this group of pins 5v to 5V from USB cable (the cut one mentioned before) and ground to the USB cable's ground.
* ESP32-C3
  * pin 9 to TX of RS232 board
  * pin 10 to RX of RS232 board
  * Pins 5V and ground - to the accordingly 5V and ground pins of RS232
* USB-C to USB-A dongle connected to:
  * USB-C to ESP32
  * USB-A (female) - to USB-A male-to-male dongle
  * other part of USB-A male-to-male dongle - to USB-A port (separate, with exposed pins)
* USB-A port
  * 5V and ground - to cut-cable USB-A
  * data pins - to the data pins of USB-A cut-cable
* Schematics: ![Schematics](https://github.com/Eugeniusz-Gienek/ai_cam_auth_HLK-TX510/blob/a261eaeb50e7b2ec7f7017d3c84c3eb3419dda67/.github/scheme_hlk-tx510.png)

3. It is beneficial to introduce a small passive USB swich, 'cause we have basically 2 USB-A male connectors to connect to our PC.

4. Result draft looks like this (yes, I know - PERFECTLY messy):
![Result](https://github.com/Eugeniusz-Gienek/ai_cam_auth_HLK-TX510/blob/3abec71558852439275f95ca687f49c0a3d55702/.github/HLK-TX510-ESP32-C3-SUPER-MINI.jpg)
...and installed in place:
![Installation](https://github.com/Eugeniusz-Gienek/ai_cam_auth_HLK-TX510/blob/18ae18c19381022e21c1a484245f2339247ebc52/.github/working-result-view.png)

https://github.com/Eugeniusz-Gienek/ai_cam_auth_HLK-TX510/assets/5231798/4ab42ea6-568a-49e3-ba63-ad3857cbeab7

5. You can 3D print a shell for the device: [model](https://github.com/Eugeniusz-Gienek/ai_cam_auth_HLK-TX510/tree/main/ShellFor3Dprint) is attached.
![Shell photo 1](https://github.com/Eugeniusz-Gienek/ai_cam_auth_HLK-TX510/blob/main/.github/Shell1.png)

![Shell photo 2](https://github.com/Eugeniusz-Gienek/ai_cam_auth_HLK-TX510/blob/main/.github/Shell2.png)

![Shell photo 3](https://github.com/Eugeniusz-Gienek/ai_cam_auth_HLK-TX510/blob/main/.github/Shell3.png)


# Software
1. Clone repo to some directory (for example `/opt/ai_auth`) and cd into it
2. Verify if you have python and python-venv packages installed in the system. Check if there is git installed as well.
3. run `sudo install_cam_auth.sh` file. Wait until it does its thing. Yes, we have to have it from root.
4. create udev rules to make the devices accessible and fully writable. Foe example, in my case I have created a file `/etc/udev/rules.d/50-ai-auth.rules` with the following content:
```
KERNEL=="ttyACM0", MODE="0777"
KERNEL=="ttyUSB0", MODE="0777"
```
Easy, right?

5. Reload udev rules: `sudo udevadm control --reload-rules`
6. edit `/etc/pam.d/system-auth` file. Add at the beginning (!) the following line:
`auth        sufficient  pam_exec.so seteuid /usr/bin/sudo /opt/ai_auth/ai_cam_auth.sh`
(definitely adjust path to the file if different)
It is assumed that:
* user trying to log in is able to use sudo
* sudo is installed
* in `sudo visudo` you have added script to non-password execution like this: `ALL ALL=(root) NOPASSWD: /opt/ai_auth/ai_cam_auth.sh`

so the file will look like this (mine as example):
```
auth        sufficient  pam_exec.so seteuid /usr/bin/sudo /opt/ai_auth/ai_cam_auth.sh                                                                                    
auth        required    pam_env.so                                                                                                                         
auth        requisite   pam_faillock.so preauth                                                                                                            
auth            [success=1 default=ignore]	   pam_unix.so nullok  try_first_pass                                                                         
auth        [default=die]   pam_faillock.so authfail                                                                                                       
account     required    pam_unix.so                                                                                                                        
account         required        pam_faillock.so                                                                                                            
password    required    pam_passwdqc.so config=/etc/security/passwdqc.conf                                                                                 
password    required    pam_unix.so try_first_pass use_authtok nullok sha512 shadow                                                                        
session     required    pam_limits.so                                                                                                                      
session     required    pam_env.so                                                                                                                         
session     required    pam_unix.so
```
7. Upload `esp32_code.py` to ESP32 as main.py file. Optionally create board_config.py file on ESP32 with the variables you'd like to set.
8. upload `users_list.py` to ESP32 as `users_list.py` file. Adjust if needed. Well, firstly definitely copy `esp32_users_list.py.examply` to `users_list.py` file and adjust to your needs.
9. copy `config.ini.example` to `config.ini` file and adjust to your needs.
9. copy `users.ini.example` to `users.ini` file and adjust to your needs.
11. Basically the software part is done.

# BIG THANK YOU
* [These guys](https://www.reddit.com/r/linuxquestions/comments/16rngtt/can_we_write_pam_module_in_bash_does_my_project/)
* [This guy](https://blakadder.com/hlk-tx510/)
* [This guy](https://www.youtube.com/watch?v=8hKpQvw1nNw)
