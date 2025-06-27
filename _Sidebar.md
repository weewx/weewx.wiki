[[[http://weewx.com/images/weewx-logo-457x437.png  | width = 50px ]] ](http://www.weewx.com)
# look at the messages only from the weewx service
sudo journalctl -u weewx

# view all of the message contents, not just the first few words of each line
sudo journalctl -u weewx | more

# view the messages from the weectl utility
sudo journalctl -t weectl

# view messages from both weewxd and weectl
sudo journalctl -t weewxd -t weectl

# view messages from every WeeWX process as they arrive and save to file
sudo journalctl -f -t weewxd -t weectl | tee ~/weewx.log
