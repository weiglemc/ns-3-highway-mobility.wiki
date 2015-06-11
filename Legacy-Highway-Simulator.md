# Installation #

  1. Get a local copy of the ns-3 from https://www.nsnam.org/ns-3-8/

  1. Create a diretory named "vanet-highway" inside "my-ns-3-directory" and copy the source code and headers files found in [vanet-highway.zip](https://github.com/weiglemc/ns-3-highway-mobility/releases/download/dec11/vanet-highway.zip) from [Releases](https://github.com/weiglemc/ns-3-highway-mobility/releases).
  1. Add this line to the wscript file inside my-ns-3-directory.
```
bld.add_subdirs('vanet-highway') 
```

# How To Run #
ns-3 experiments can be run using Python waf command.
Experiment names are usually defined in their corresponding wscripts usually exist inside their directory.

## Example 1 ##
The following command will simply run a pre-existing ns-3 application called hello-simulator. Inside my-ns-3-directory:
```
./waf --run "hello-simulator"
```

Use this command to see list of all existing experiments:
```
./waf --run all
```

## Example 2 ##
We have provided an example code and test. Our example code accepts command line arguments. The example can be run with the following command:
```
./waf --run "vanet-highway-test -time=60 -rn=1" 
```
This will run highway for 60 seconds with run-number set to 1 with default values.

You should see output similar to:
```
at t=15.0001 vehicle 5 received message=[1 500 has blocked the road at x=500 direction=1 lane=0]
at t=20.0001 vehicle 5 received message=[1 500 has blocked the road at x=500 direction=1 lane=0]
...
at t=55.0003 vehicle 1 received message=[police is at the location x~500 to observe the case with id=1]
```

### Command Line Arguments ###
Use this command to see list of all command line arguments defined for vanet-highway-test.
```
./waf --run "vanet-highway-test --PrintHelp"
```


# ns-3 Versions Supported #

The patch provided is based on ns-3.8, but a commenter has suggested a fix for ns-3.9 and higher.

In Highway.cc, replace wifia-6mbs with OfdmRate6Mbps in the following line:
```
m_wifiHelper.SetRemoteStationManager ("ns3::ConstantRateWifiManager","DataMode", StringValue ("wifia-6mbs"));
```
So, the resulting line should be
```
m_wifiHelper.SetRemoteStationManager ("ns3::ConstantRateWifiManager","DataMode", StringValue ("OfdmRate6Mbps"));
```

**Note:** We have not tested this fix ourselves.

# Documentation #
  1. You can download documentation at [vanet-highway-doc.zip](https://github.com/weiglemc/ns-3-highway-mobility/releases/download/dec11/vanet-highway-doc.zip)
  1. Or visit [Doxygen-generated documentation](http://www.cs.odu.edu/~inets/files/ns3-highway-doc/)
