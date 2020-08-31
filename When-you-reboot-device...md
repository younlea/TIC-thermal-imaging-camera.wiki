//init v4l2loopback node  
$sudo modprobe v4l2loopback video_nr=4  

//set usb device mode  
$sudo modprobe -r dwc2 && sudo dtoverlay dwc2 dr_mode=host && sudo modprobe dwc2  

If you want automatically launch upper cmd..you can add below file  

sudo vim /etc/profile.d/bash_completion.sh  
>> sudo modprobe v4l2loopback video_nr=4  
>> sudo modprobe -r dwc2 && sudo dtoverlay dwc2 dr_mode=host && sudo modprobe dwc2  

And, If you want to start seekware-stream on booting time.   
you can add below files for automatically launch.  
sudo vim /etc/xdg/lxsession/LXDE-pi/autostart  
>> @lxterminal -e seekware-stream  

