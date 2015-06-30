# Baseline camera mesaurements

![Latency](http://webuser.uni-weimar.de/~gibo7890/lfm/roboter.png)

# Measurement of single components
## From Touch to Socket Send
As the monkeyrunner tool does not run on the Raspberry Pi, the following measurements were taken using a Wifi access point on a MSI GP70 notebook.
A monkeyrunner (Jython) script was used to inject 100 touch events to the frontend's shoot button. The corresponding event times were stored in a file. Furthermore, the output of  **sudo tcpdump -i wlan0 dst 10.42.0.1 and port 53000 > tcp_file** was saved. Another Python script evaluated the time differences between the touch injection and the arrival of the corresponding packet. In order to just measure the part on the device, an average ping time of 20.142 ms / 2 = 10.071 ms was substracted from the results.

Average latency: 19.78582 ms<br>
Standard deviation: 6.126744351701899 ms

## Network Time
Ping to Raspberry on Samsung Galaxy S3 Mini<br>
**ping -c 100 29.4.93.1**<br>
min / avg / max / mdev<br>
3.479 / 19.482 / 36.285 / 4.234 ms<br>

--> average one-way network latency is 19.482 ms / 2 = 9.741 ms
19.78582 ms
## Packet arrival to Event Device
Time between package arrival at Raspberry and event timestamp.<br>
**sudo tcpdump -i wlan0 dst 29.4.93.1 and port 53000 > tcp_output**<br>
**sudo evtest /dev/input/event3 > event_output**<br>
The two files were parsed with a python script and the timestamps compared.<br>

Test case: 100 events (50 presses on shoot button) on Samsung Galaxy S3 Mini<br><br>
Average latency: 0.84197 ms<br>
Standard deviation: 0.37471452986091813 ms

## Event Device to Game Response
Add the following function as a member of Player class (source: http://www.informit.com/articles/article.aspx?p=23618&seqNum=8):

    void Player::print_time()
    {
        struct timeval tv;
        struct tm* ptm;
        char time_string[40];
        
        gettimeofday(&tv, NULL);
        ptm = localtime(&tv.tv_sec);
        strftime(time_string, sizeof(time_string), "%Y-%m-%d %H:%M:%S", ptm);
        printf("%s.%06ld\n", time_stringg, tv.tv_usec);
    }

Function is called in Player::shoot() after the outline color has been set to white. In order to record the prints, **sudo ./build/mmm-ball > game_output** was used.

From the previous data series, just the BTN_A 1 events make the player shoot (BTN_A 0 is just a reset). This results in 50 shots for the 100 events from the previous dataset. A Python script compared the timestamps to the timestamps of the corresponding event as shown by **sudo evtest /dev/input/event3 > event_output**.

Average latency: 8.89302 ms<br>
Standard deviation: 4.665735943830407 ms

## Summary
Touch Event --> Socket send: 19.78582 ms<br>
Socket Send --> Socket receive: 9.741 ms<br>
Socket Receive --> Event device: 0.84197 ms<br>
Event device --> Game Shoot: 8.89302 ms<br>

Total: 39.26181 ms

We may need to add another 1/60 s = 16.6 ms due to the refresh rate of the display. We assume the remaining time is needed by the device in order to register the touch event.

![Latency Pipeline](http://webuser.uni-weimar.de/~lopa1693/mmm/lat_pipeline.jpg)

## Touch screen latency
http://developer.sonymobile.com/2014/07/02/understanding-touch-responsiveness-touchscreen-technology-series-2/<br>
http://www.digitaltrends.com/computing/google-touchbot-chrome-android-lag/