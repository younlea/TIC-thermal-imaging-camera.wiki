If you want to install for seekthermal camera sdk, Please use below flow. 

$mkdir source  
$cd source/  
$git clone https://github.com/younlea/TIC-thermal-imaging-camera  
$cd TIC-thermal-imaging-camera/  
$cd SDK/  
$cd SDK_v3.4/  
$unzip Seekware_SDK_3.4.1.0.zip  
$cd Seekware_SDK_3.4.1.0/  

sudo cp driver/udev/10-seekthermal.rules /etc/udev/rules.d/  
sudo udevadm control --reload  
sudo apt install libusb-1.0-0-dev libsdl2-dev  
sudo apt install libsdl2-dev  
sudo cp lib/arm-none-linux-gnueabihf/libseekware.so* /usr/lib  
sudo mkdir /usr/include/seekware  
sudo cp include/seekware/seekware.h /usr/include/seekware/  
