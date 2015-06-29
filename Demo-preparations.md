# Settings and flags for logging
MMM-Ball should log timestamps of connects and disconncects: **sudo ./build/mmm-ball > mmm-ball-output-file** <br>
Raspberry Pi needs correct HDMI mode to work on beamers: switch hdmi_group = 2 and hdmi_mode = 58 in **/boot/config.txt** and the resolution becomes 1680x1050 @ 60 Hz <br>
Enable logging for dnsmasq: After everything is done - **sudo cat /var/log/syslog | grep dnsmasq > dnsmasq-event-output**