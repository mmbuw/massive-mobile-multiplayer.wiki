# Camera mesaurements

![Latency](http://webuser.uni-weimar.de/~gibo7890/lfm/roboter.png)


# From Touch to Socket Send

# Network Time
Ping to Raspberry on Samsung Galaxy S3 Mini<br>
ping -c 100 29.4.93.1<br>
min / avg / max / mdev<br>
3.479 / 19.482 / 36.285 / 4.234 ms<br>

--> average one-way network latency is 19.482 ms / 2 = 9.741 ms

# Packet arrival to Event Device
Time between package arrival at Raspberry and event timestamp.<br>
sudo tcpdump -i wlan0 dst 29.4.93.1 and port 53000 > tcpdumpfile<br>
sudo evtest /dev/input/event3 > eventdumpfile<br>
The two files were parsed with a python script and the timestamps compared.<br>

Test case: 100 events (50 presses on shoot button) on Samsung Galaxy S3 Mini<br>
Average latency: 0.66706 ms<br>
Standard deviation: 0.3498767119077141 ms

# Event Device to Game Response