# Hardware
1. Requirements:
* HLK-TX510 test suit (HLK-TX510 demo board, HLK-TX510_2.8_KIT_V1.1 - whatever it is called nowadays) - can be bought for example [from manufacturer website](https://www.hlktech.net/index.php?id=1199)
* ESP32 (in my case it is ESP32-C3 super mini - pinout [for example here](https://forum.arduino.cc/t/esp32-c3-supermini-pinout/1189850))
* RS232 to TTL Converter Module (like [this](https://www.seeedstudio.com/RS232-to-TTL-Converter-Module-p-1684.html))
* USB to RS232 dongle (for example [Digitus DA-70156](https://www.tme.eu/en/details/da-70156/kable-i-adaptery-komputerowe/digitus/))
* a bunch of wires
* USB-A cable to be cut (with data pins! not only power!)
* patience
2. Connect according to schematics (TBR)
3. Result looks like this (yes, I know - PERFECTLY messy):
![Result](https://github.com/Eugeniusz-Gienek/ai_cam_auth_HLK-TX510/blob/3abec71558852439275f95ca687f49c0a3d55702/.github/HLK-TX510-ESP32-C3-SUPER-MINI.jpg)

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
`auth        sufficient  pam_exec.so seteuid /opt/ai_auth/ai_cam_auth.sh`
(definitely adjust path to the file if different)
so the file will look like this (mine as example):
```
auth        sufficient  pam_exec.so seteuid /opt/ai_auth/ai_cam_auth.sh                                                                                    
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
7. Basically the software part is done.

