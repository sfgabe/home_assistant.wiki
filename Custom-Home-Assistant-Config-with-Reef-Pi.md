I control my 2 small aquariums (one 40 gal fresh, one 15 gal nano reef) with a combination of Home Assistant (which also takes care of my apartment) and [Reef-pi](https://reef-pi.github.io).

I wanted the tanks to mirror specific locations as much as possible. For example, I’m querying various sites to get daily water temp, tide, and weather data.
 
Through automations on the reef tank:
* Water temperature changes daily accordingly, dropping to lower averages at night, and higher at midday depending on the data coming from a reef in Bali. 
* Lights fade up and down according to sunrise / sunset times, and offset by two hours so the late-waking humans can enjoy the tank. 
* High and low tides control the wavemaker on/off according to a script that increases intensity at mid-tide change for that specific location. 

The freshwater tank is setup in a similar way, but targeted to a spot in the Amazon River instead. Amazon water temp data is hard to find so I had to go with monthly averages in a text file, but the rest is the same.

You can read about the hardware details of the Reef-pi controller [on Thingiverse, with the enclosure files](https://www.thingiverse.com/thing:3222619)

Improvement has become a never-ending project but I think it’s pretty cool so I wanted to share. Will update this repository as I can.

**Some other resources for aquarium control:**
* [My build thread on reef2reef](https://www.reef2reef.com/threads/reef-pi-home-assistant-build.525856)
* [Home Assistant Community Thread on Aquarium Control](https://community.home-assistant.io/t/going-to-next-level-of-aquarium-automation-whos-with-me/18486/242)
* [Reef-pi on Github](https://reef-pi.github.io)
* [Reef-pi tutorials on Adafruit](https://learn.adafruit.com/reef-pi-installation-and-configuration/introduction)
* [Reef2Reef: Reef-pi Build Thread](https://www.reef2reef.com/threads/reef-pi-an-opensource-reef-tank-controller-based-on-raspberry-pi.289256)
* [Thingiverse Reef-pi Group](https://www.thingiverse.com/groups/reef-pi) for some 3D printed components
* [MotionEye](https://github.com/ccrisan/motioneye/) for external video feeds of the tanks
* [Twitter @Octo_Cam_Bot](https://twitter.com/Octo_Cam_Bot)

![Bali Biotope Tab](https://raw.githubusercontent.com/sfgabe/home_assistant/master/reef-UI-homeassistant.png)
--
![Amazon Biotope Tab](https://raw.githubusercontent.com/sfgabe/home_assistant/master/ha_amazon.jpeg)

## Updates:
### February 2019
* I've switched the feeder to a continuous rotation auger type [on Thingiverse here](https://www.thingiverse.com/thing:301532). The barrel type was pulling in too much moisture and getting gunked up. The python script for running it off of a pi is "fishfeeder360.py" in [my scripts repository](https://github.com/sfgabe/custom_scripts) 
* There is an auto top off timer that switches one of the reef-pi pumps to a 10 minute "diurnal light" cycle, this is a bit of a hack until reef-pi has a more integrated approach to scheduling short time periods on a PWM circuit (currently, minimum is 2 hours). With ramp up time it amounts to about 8 minutes of top off every night. Home Assistant sends this schedule nightly via an API call in automations.yaml
* There is a pump that cycles water from a small sump, Home Assistant runs this every three minutes until Reef-pi sees the float switch go Low (usually about a minute), then it has time to fill again.
* The Amazon Tank is now combined with a aquaponic system [as seen here on Thingiverse](https://www.thingiverse.com/thing:3356584). The lightswitch and plant_waterer scripts in [my scripts repository](https://github.com/sfgabe/custom_scripts) are triggered by a Home assistant automation. This also allows for gradual water changes.