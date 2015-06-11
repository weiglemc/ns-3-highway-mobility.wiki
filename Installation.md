## Step 1 ##
  1. Get a local copy of the ns-3 from https://www.nsnam.org/ns-3-8/

## Step 2 ##
  1. Create a directory named "vanet-highway" inside "my-ns-3-directory" and copy the source code, header files, and subfolders found in [vanet-highway-version2.zip](https://github.com/weiglemc/ns-3-highway-mobility/releases/download/dec11/vanet-highway-version2.zip) from [Releases](https://github.com/weiglemc/ns-3-highway-mobility/releases).


## Step 3 ##
  1. Add this line to the wscript file inside "my-ns-3-directory"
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
./waf --run 'vanet-highway-test --project=./vanet-highway/Examples/SimpleStraightHighway.xml --enablevehiclereceive=1'
```
This will run highway for 30 seconds.  Two files will be created in "my-ns-3-directory".  "vehicleTrace.csv" will contain information on vehicle location.  "networkTrace.csv" will contain information on messages received by vehicles.
vehicleTrace.csv has the following columns:
```
Simulation Time (Nanoseconds)
Vehicle ID (Integer)
Type ID (0 for Vehicle, 1 for Obstacle, 2 for traffic light)
X Position (double)
Y Position (double)
Direction (double)
Velocity (double)
Acceleration (double)
```

networkTrace.csv has the following columns:
```
Simulation Time (Nanoseconds)
Vehicle ID (Integer)
Message (String)
User Index (an integer based on the type of message)
```

### Command Line Arguments ###
Use this command to see list of all command line arguments defined for vanet-highway-test.
```
./waf --run "vanet-highway-test --PrintHelp"
```
