#Changing Bandwidth Threshold (Advanced)

By default, if the network bandwidth falls below 1 Mbps, computation location will switch from server to client. This value was useful in testing, but it is not necessarily the actual minimum speed required for this project to function.

Should you want to reuse this code for other projects or tighten the bandwidth threshold, this value can be changed by editing `cloud_robotics/scripts/diagnose.py`. Just change the `minBW` variable to the desired value (in kbps).