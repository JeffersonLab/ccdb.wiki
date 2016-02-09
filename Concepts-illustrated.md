

Lets imagine we have some simple example of calibration data. Say, "target position" which is defined by 3 coordinates x, y, z (represented by float numbers). 

In general, what is desired from calibration database, is that if user asks for "target position" (say, calling in C++):
```cpp
auto data = calibration->GetCalib("/target/position");
```
He gets "the right data" in the current context
```cpp
if (data["z"] > 30) ...
```
"The current context" is the key words here, because the values of target position could be different for different runs. Values could change with time, if more precise calibrations are performed. CCDB allows to have branching or variations of values (see chapter...). 

 It is illustrated by the next picture:

[[images/target_position_sample.png]]
**The picture illustrates how data may vary depending on run range or time **

### Namepath
The desired set of values is identified by name. The name string is unique
across all detector systems. Forward slash(/) is used to specify a hierarchical
namepath.

For example:
```
/target/position
/FDC/driftvelocity/timewalk_parameters
/FDC/base_time_offset
```

This allows implementors of individual detector systems to specify a
hierarchy with as much or little depth as is needed given their complexity.

***Namepath format:***
Allowed symbols are a-z, A-Z, 0-9, '_' and '-'. There is no space or special symbols
allowed in the namepath. Such considerations simplifies the console management
and database validation of namepath objects.

```
/My-path/to/data_01            #Ok
/Some...thing/is wrong here!   #ERROR illegal symbols '...' and '!', spaces
```

### Tables (Type tables)
The concept of data is represented in CCDB by tables. Each name-path corresponds to a table. While data values may change, "the shape" of the table is strictly defined. CCDB uses term "Type table" for definition of the table. 
Table consists of columns and rows. Each column may have its own type and name (see below). 
[[images/target_position_naming.png]]

In our example with target position, when one says "/target/position", the talk is about table of 3 float columns and 1 row. Whatever the values of /target/position are, it is always 1 row of "x", "y", "z" columns.

***Column names:***
Columns may have or don't have names. 
The ```/FDC/driftvelocity/timewalk_parameters``` parameters may have members
identified by either name or position. For example, it may contain 3 values:
"slope", "offset", and "exponent". By contrast, a set of constants with a
namepath "/FDC/CathodeStrips/pedestals" may have 100 values identified simply
as 0, 1, 2, 3, ...
***Column types:***
Column may be of the next types:

- int 
- uint
- long
- ulong
- bool
- double
- string





\end{verbatim}

