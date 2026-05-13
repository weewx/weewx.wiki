# Get data from Davis Envoy8x

I read some older notes that the Envoy 8x is not supported as there is no LOOP command.
As a long term owner of an 8x I found some ways to interact with it similar to Vantage Pro2.
As the device is old and out of the portfolio already I just wanted to share my findings with Envoy 8x fans and owners.

Envoy 8x can receive data from up to 8 ISS transmitters
Hardware type is 18
Some serial sniffing helped finding the LOOP command.
LOOP commands for the 8 channels are:
LOOPCH 0
LOOPCH 1
...
LOOPCH 7
EEBRD 145 20 is called regularly, seems to be used to wake up the console

Other commands that work
DMP, DMPAFT, ALARMS, VER, NVER, GETTIME