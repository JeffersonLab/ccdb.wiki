

Lets imagine we have some simple example of calibration data. Say, "target position" which is defined by 3 coordinates x, y, z (represented by float numbers). 

In general, what is desired from calibration database, is that if user asks for "target position" (say, calling in C++):
```cpp
auto data = calibration->GetCalib("/target/position");
```
He gets "the right data" in the current context
```cpp
if (data["z"] > 30) ...
```
"The current context" is the key words here, because the values of target position could be different for different runs. Values could change with time, if more precise calibrations are performed. CCDB allows to have branching or variations of values (see chapter...). It is illustrated by the next picture:

[[images/target_position_sample.png]]
**The picture illustrates how data may vary depending on run range or time **


[[images/target_position_naming.png]]
