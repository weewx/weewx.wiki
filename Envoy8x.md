# Get data from Davis Envoy8x

I read some older notes that the Envoy8x is not supported in WeeWX as there is no LOOP command. 
As a long term owner of an Envoy8x I found some ways to interact with it similar to Vantage Pro2.
As the device is old and out of the portfolio already I just wanted to share my findings with Envoy 8x fans and owners.
The original tool to read data from the Envoy8x, the Weather Data Transfer Utility DTU is from 2013.
Exporting the data from there or via Weather Link always required a Windows PC running 24/7 or one of the Davis Consoles.

How to get the data from the Envoy8x console and their up to eight connected ISS transmitters.
Tested with Davis Envoy8x 6318EU with USB Data Logger.
Based on the WeeWX vantage.py driver there are several commands that work with Davis VantagePro, VantagePro2, or VantageVue, that work also with Envoy8x.
VER
NVER
GETTIME
and most other GET and SET commands

The most important command to get the weather data is the LOOP command.
As the Envoy can receive data from up to eight ISS receivers there is a LOOP command per ISS channel. 
Envoy8x sends the data in the LOOP2 packet format.  
LOOPCH 0  
LOOPCH 1  
...  
LOOPCH 7  

EEBRD 145 20  is called regularly before LOOPCH commands, it seems to be used to wake up the console.  

Hardware type is 18  

I don't have the time to build and test a full Envoy8x driver for WeeWX.  
If someone is interested to build it I'm happy to support.
