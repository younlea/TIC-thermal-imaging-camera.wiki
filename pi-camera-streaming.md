# pi side  
pi@raspberrypi:~ $ raspivid -o - -t 0 -w 640 -h 360 -fps 25 | cvlc -vvv stream:///dev/stdin --sout '#standard{access=http, mux=ts, dst=:8090}' :demux=h264 &  

# 노출 모드, 화이트벨런스
-br 50 (이미지 밝기)   
-ex auto (자동 노출모드)  
-awb auto (자동 화이트벨런스)  
https://wikidocs.net/3251  

# pc side  
vlc에서는 http://192.168.1.xxx:8090