![Grove Pi With DHT11 Sensor](https://github.com/InitialState/grovepi/wiki/img/GrovePiDHT11.jpg)

The DHT11 is a wimpy, low-precision digital humidity and temperature sensor (+/- 1° C precision). If you really want to capture temperature/humidity, you really need to go buy the DHT22 b/c it is accurate to a few decimal places. The DHT22 is the white sensor and the DHT11 is the blue one. 

1) Plug your DHT11 into D4 on the GrovePi+ (you can plug it into any of the 'D' ports, but you have to match the script settings with where you plugged it into). 

2) Power on your Pi and navigate to the directory of choice. When I created this tutorial, I created a grovepi directory
```
$ cd ~/
$ mkdir grovepi
```

3) Copy the GrovePi DHT Python script at https://github.com/InitialState/grovepi/blob/master/grovepi-dht.py to a new file.
```
$ nano dht.py
copy/paste the contents of https://github.com/InitialState/grovepi/blob/master/grovepi-dht.py into nano
```

4) Modify the user settings at the top of this file accordingly
```
# --------- User Settings ---------
# The DHT_SENSOR_TYPE below may need to be changed depending on which DHT sensor you have:
#  0 - DHT11 - blue one - comes with the GrovePi+ Starter Kit
#  1 - DHT22 - white one, aka DHT Pro or AM2302
#  2 - DHT21 - black one, aka AM2301
DHT_SENSOR_TYPE = 0
# Connect the DHT sensor to one of the digital pins (i.e. 2, 3, 4, 7, or 8)
DHT_SENSOR_PIN = 4
# Initial State settings
BUCKET_NAME = ":partly_sunny: Indoor Weather"
BUCKET_KEY = "dht012715"
ACCESS_KEY = "PLACE YOUR INITIAL STATE ACCESS KEY HERE"
# Set the time between sensor reads
MINUTES_BETWEEN_READS = 1
CONVERT_TO_FAHRENHEIT = True
# ---------------------------------
```

You will need to change the DHT_SENSOR_TYPE variable to 0 to specify the DHT11. You will also need to place your Initial State access key (found in your Initial State account settings) in the ACCESS_KEY variable assignment. If you do not do this, your data will not be streamed into your Initial State account, making you very sad and frustrated. 

> Note: You should copy/paste your Initial State ACCESS_KEY if at all possible to avoid any mistakes. Your ACCESS_KEY is case sensitive. 

There is a MINUTES_BETWEEN_READS variable that you can modify if you want to take data more frequently (e.g. set this to .1 to take data every 6 seconds).

5) Save and exit
``` 
CTRL+X
Y
```

6) Run this script
```
$ sudo python dht.py
```

> Note: If you get an error such as "ImportError:cannot import name grovepi", you may need to run your GrovePi scripts from within the GrovePi python directory. Try the following: 

> $ cd /home/pi/Desktop/GrovePi/Software/Python

> $ cp ~/grovepi/dht.py .

> $ nano dht.py

> Modify line 1 from "from grovepi import grovepi" to "import grovepi" 

> CTRL+x

> y

> $ sudo python dht.py

7) Go to your Initial State account and look for a new bucket called "⛅️ Indoor Weather" (you may have to refresh the browser page to see the new bucket). Click on this bucket then click on the Tiles icon.


[<< Part 2: DHT22 Temperature and Humidity Sensor](Part-2.-DHT22-Temperature-and-Humidity-Sensor) - [Part 3: Wunderground >>](Part-3.-Wunderground)