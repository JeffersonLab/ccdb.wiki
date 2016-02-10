##Introduction
Lets imagine we have some simple example of calibration data. Say, "target position" which is defined by 3 coordinates x, y, z (represented by float numbers). 

In general, what is desired from calibration database, is that if user asks for "target position" (say, calling in C++):
```cpp
auto data = calibration->GetCalib("/target/position");
```
He gets "the right data" in the current context
```cpp
if (data["z"] > 30) ...
```
"The current context" is the key words here, because the values of target position could be different for different runs. Values could change with time, if more precise calibrations are performed. One may could have its own version of data. 

[[images/target_position_sample.png]]

Actually, the picture above shows ccdb data treating features:

- Data depends on run number
- History mechanism. CCDB gets the latest data by default, but one always can use earlier versions
- Branching (or "variations"). Ability to create and work with alternative versions of the data


## Terms and concepts
[[images/target_position_naming.png]]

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

<br>
### Tables (Type tables)
Each name-path corresponds to a table. While data values may change, "the shape" of the table is strictly defined. Since a term "table" could be ambiguous. CCDB uses term "Type table" for definition of tables, and data set/constants set for the data related to the type table. 
Table consists of columns and rows. Each column may have its own type and name (see below). 


In our example with target position, name-path "/target/position" is a type table, defining that the data consists of 3 float columns and 1 row. Whatever the values of /target/position are, it is always 1 row of "x", "y", "z" columns.

***Column names:***
Columns may have or don't have names. 

The "/target/position" example have 3 columns "x", "y", "z". Each could be also identified as 0, 1, 2.

Another example, the ```/FDC/driftvelocity/timewalk_parameters``` parameters may have members
"slope", "offset", and "exponent". 

By contrast, a set of constants with a
namepath "/FDC/CathodeStrips/pedestals" may have 100 values identified simply
as 0, 1, 2, 3, ...

***Column types:*** Column may be one of the types:  
int, uint, long, ulong, bool, double, string


<br>
### Data and Assignments
The table may have different sets of data. Each set of data has at least one "assignment" (or one could call it the header). It holds the information about data:

- ***run range*** - runs for which the data is valid
- ***creation time*** - Creation time of the assignment. Used for the history feature
- ***variation*** - Name of the variation. (variations description is further)
- ***comment*** - Any useful comments about the data

One could say that assignment shows the context when the data "is correct". 

A set of data can have several assignments. This allows to use the same database record with data for different run ranges. 

[[images/target_position_assignments.png]]

