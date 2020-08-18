//init v4l2loopback node  
$sudo modprobe v4l2loopback video_nr=4  

//set usb device mode  
$sudo modprobe -r dwc2 && sudo dtoverlay dwc2 dr_mode=host && sudo modprobe dwc2  


