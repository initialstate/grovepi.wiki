![Grove Pi Kit](https://github.com/InitialState/grovepi/wiki/img/WundergroundGrovePi.jpg)

Let's put our GrovePi and Wunderground skillz together to create a super indoor/outdoor weather dashboard. Connect a DHT22 sensor (or DHT11 sensor) to D4 of the GrovePi. We will be using  https://github.com/InitialState/grovepi/blob/master/wunderground-grovepi-dht22.py for this step. Copy and paste this file into your Pi. 

Modify the user section at the top of this file:
```
# --------- User Settings ---------
# The DHT_SENSOR_TYPE below may need to be changed depending on which DHT sensor you have:
#  0 - DHT11 - blue one - comes with the GrovePi+ Starter Kit
#  1 - DHT22 - white one, aka DHT Pro or AM2302
#  2 - DHT21 - black one, aka AM2301
DHT_SENSOR_TYPE = 1
# Connect the DHT sensor to one of the digital pins (i.e. 2, 3, 4, 7, or 8)
DHT_SENSOR_PIN = 4
SENSOR_LOCATION_NAME = "Office"
# Wunderground settings
STATE = "CA"
CITY = "San_Francisco"
WUNDERGROUND_API_KEY = "PLACE YOUR WUNDERGROUND API KEY HERE"
# Initial State settings
BUCKET_NAME = ":partly_sunny: " + CITY + " Weather"
BUCKET_KEY = "wu012715"
ACCESS_KEY = "PLACE YOUR INITIAL STATE ACCESS KEY HERE"
# Set the time between sensor reads
MINUTES_BETWEEN_READS = 15
CONVERT_TO_FAHRENHEIT = True
# ---------------------------------
```

Make sure you set your DHT sensor type, city, state, and Initial State access key!!

Run the script on your Pi:
```
$ sudo python wunderground-grovepi-dht22.py
```

If you are ssh'ing into your Pi and want this script to run uninterrupted for a long time, run the script using the nohup (no hang-up) command:

```
$ nohup sudo python wunderground-grovepi-dht22.py &
```

After a couple of days, it is interesting to compare the temperature changes in your room versus the temperature changes outside. Same with humidity. You can compare data from different time periods using the Tiles timeline at the top and the compare function:

![Tiles Dashboard](https://initialstate.uservoice.com/assets/92932152/TilesTimespanCompare.gif)

If you want to add more sensors to the same dashboard, simply send the data to the same BUCKET_KEY specified in the User Settings (along with the same ACCESS_KEY). These additional sensors can be on any device and located anywhere and still send data to the same bucket. For example, you could have 10 different temperature sensors connected to 10 different types of single-board computers (Pi, Arduino, BeagleBone, Edison) and have them all streaming data into your one super dashboard.  

[<< Part 3: A Wunderground Dashboard](Part-3.-A-Wunderground-Dashboard)