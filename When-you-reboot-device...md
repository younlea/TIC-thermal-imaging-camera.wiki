//init v4l2loopback node  
$sudo modprobe v4l2loopback video_nr=4  

//set usb device mode  
$sudo modprobe -r dwc2 && sudo dtoverlay dwc2 dr_mode=host && sudo modprobe dwc2  

If you want automatically launch upper cmd..you can add below file  

sudo vim /etc/profile.d/bash_completion.sh  
---------------------------------------------------------------------------------------------
 1 bash_completion.sh                                                                                                X
 # Check for interactive bash and that we haven't already been sourced.  
 if [ -n "${BASH_VERSION-}" -a -n "${PS1-}" -a -z "${BASH_COMPLETION_VERSINFO-}" ]; then  

     # Check for recent enough version of bash.  
     if [ ${BASH_VERSINFO[0]} -gt 4 ] || \  
        [ ${BASH_VERSINFO[0]} -eq 4 -a ${BASH_VERSINFO[1]} -ge 1 ]; then  
         [ -r "${XDG_CONFIG_HOME:-$HOME/.config}/bash_completion" ] && \  
             . "${XDG_CONFIG_HOME:-$HOME/.config}/bash_completion"  
         if shopt -q progcomp && [ -r /usr/share/bash-completion/bash_completion ]; then  
             # Source completion code.  
             . /usr/share/bash-completion/bash_completion  
         fi  
     fi  

**     sudo modprobe v4l2loopback video_nr=4  **
     **sudo modprobe -r dwc2 && sudo dtoverlay dwc2 dr_mode=host && sudo modprobe dwc2  **
     **~/source/TIC-thermal-imaging-camera/example/seekware-stream-v3/seekware-stream &  **

 fi

