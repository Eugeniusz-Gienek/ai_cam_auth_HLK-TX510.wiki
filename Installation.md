# Hardware:
TBR

# Software:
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

