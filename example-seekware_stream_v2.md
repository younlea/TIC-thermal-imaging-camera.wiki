[link](http://sulac.egloos.com/6680662)   

we need below package.  
HW : respberrypi4, seekthermal J2 or J3 module.  
SW :  raspberrypi side 
         - seekthermal sdk : https://github.com/younlea/TIC-thermal-imaging-camera  
         - v4l2loopback : https://github.com/umlaeute/v4l2loopback  
        - vlc : https://www.videolan.org/index.ko.html  
         windows side   
         - vlc player : https://www.videolan.org/index.ko.html  
  
raspberrypi seeting.   
1. download seekthermal sdk  
  $git clone https://github.com/younlea/TIC-thermal-imaging-camera.git  
  please check the step on the git page. you can install seekthermal sdk and fine sample source code.  
  
2. download v4l2loopback package and build (sudo apt-get install linux-headers)  
   (sudo apt install raspberrypi-kernel-headers)  
   if your raspberrypi os version have a problem, Please sudo apt update, sudo apt upgrade, sudo reboot ^^  
  
  $git clone https://github.com/umlaeute/v4l2loopback.git  
  $cd v4l2loopback  
  $make  
  $sudo make install  
  $sudo depmod -a   
  $sudo modprobe v4l2loopback video_nr=4  
  $ls /dev/video4  
  Now you can test v4l2loopback/example/test  << If this app is correctly working, Now you are ready for next step.   
  
3. launch stream application  
    build TIC-thermal-imaging-camera/example/seek-stream_v2  
    $sudo ./seekwear-sdl  
  
4. launch vlc server and set rtsp like (rtsp://192.168.1.xxx:8554/seekThermal)  
  
5. Now you can see on other computer.   
  