# Geekom-Missing-NVIDIA
Geekom mini PC wont recognize NVIDIA 5070 GPU.

For this project I will be trying to connect my Geekom mini PC to my NVIDIA 5070 RTX GPU. I will be addressing the issues, solutions, and equipment used along the way. 

Equipment:
- Geekom Mini PC
- NVIDIA 5070 RTX
- M.2 NVMe to OCuLink Adapter
- M.2 NVMe to OCuLink Host Adapter eGPU
- 850W Power Supply
- Trebleet eGPU Holder
- SSD 

 Connection
GPU to GPU Holder
The GPU holder I originally used was the Trebleet brand. I was using this due to it's accesibility with the use of the thunderbolt port. During the first test the power source was plugged into the Trebleet as well as the NVIDIA 5070. Display port from monitor to GPU. 

Issue:
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    
PC Crash:
The GPU was turned on before my PC. Next step was turning on the PC which led to the first issue. My PC booted but there was no display output to the monitor. In addition to this I also noticed that the PC would turn off immediatley if the power button was pressed rather than having to be held down. It was my suspicion that the PC was not even booting fully due to the GPU being plugged in. 

Trebleet recognition:
When PC was booted up and GPU was plugged into the PC the device (Trebleet rather) was recognized my the PC in Thunderbolt Manager. Main thing noticed was the fact that Thunderbolt manager noticed "Trebleet" was connected not the NVIDIA GPU. When checking Device Manager (including hidden view) no new hardware was noticed. 

Connection:
GPU to GPU Holder
At thie time of starting this project I was unaware that the Geekom mini had an occulink port inside which was used for the SSD. I decided to clone my M.2 NVMe SSD to a 2.5" SATA SSD/HDD. This time I was using the secondary GPU holder which had the occulink port. The results seemed to vary but I could never pinpoint the reason why. 

Issue: 

During the first few boots the GPU booted to a black screen. I knew my PC was booted fully however, because it would show the Geekom loading screen and then made a chime alarm signaling it was connected to my bluetooth speaker. On another occasion the display did show properly through the GPU. The reason for this is unkown, and there was nothing changed between reboots. 

I took full advantage and downloaded the NVIDIA drivers as they could not be installed previously since neither Device Manager nor NVIDIA installer could not recognize the GPU. With drivers installed I rebooted my PC with high hopes of having full use of the GPU. After the reboot I was greeted with another black screen. I was sure the pc was fully loaded because I could hear it connecting to my speaker and assumed that it would also be immediatley connecting to the internet as well. I decided to try Team Viewer as a last result and was surprised when it worked. 

Through the Team Viewer session I checked device manager and saw that the NVIDIA GPU Display Adapter was solid indicating it was connected, however it had a error_43. After doing some research I was directed to egpu.io.com community for a fix. There is a zip file provided on the site that has a high success rate. Unforntunatley for me there was no resolution of the issue and error_43 persisted. In addition I noticed that upon further reboots to check for changes. The NVIDIA GPU was greyed out in Device Manager and shown as not connected. This was strange because the PC nor GPU had any output and the and both NVIDIA GPU and my original drivers for the PC were greyed out. This would only happen when the GPU was connected by occulink. 


Solution:

At this point it was a random game of chance if the GPU would be recognized or not upon reboot. Even though drivers were finally installed in the NVIDIA app, the GPU was never able to interact directly with the Geekom mini for use. The main reason for wanting to use this GPU was for working with Large Language Models locally, and testing out Stable Diffusion. In a previous project I was able to connect the Raspberry Pi 5 to the NVIDIA 5070 and run both Open Web UI and Stable Diffusion with no issues. 

I decided turn my Raspberry Pi into a server to pass commands through in order to use the GPU. 


Will update this with process on how this was done soon. 







Resources:

https://egpu.io/forums/expresscard-mpcie-m-2-adapters/script-nvidia-error43-fixer/

