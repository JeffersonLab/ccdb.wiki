CCDB provides console tool for introspection and managing constants database. 
One can run it by 'ccdb' command. Console tools could be used as interactive shell 
or just like command shell tool. 

Usage from command line is:

```   
ccdb <ccdb arguents> command <command arguments>
```

Usage as interactive shell:

```    
     ccdb <arguments> -i 
     > command1 
     > command2 
     > ...
     > q 
```

#### Example 1. Command line:
```
                (1)                           (2)  (3)
      ccdb -c "mysql://john@localhost:999" ls /TOF/params
```
1. **-c** "mysql://john@localhost" - sets the ccdb connection string. 
   If no *-c*  flag is given, ccdb will try `CCDB_CONNECTION` environment 
   variable, then use default connection string. 

2. **ls** - is a ccdb command which returns a list of directories and tables
     that belongs to directory '/TOF/params'

3  **/TOF/params** is the argument of ls command. Like a posix shell ls.


### Example 2. Interactive:
 
```
ccdb -c "mysql://john@localhost:999" -i                  (1)
> ls /TOF/params                                         (2)
> help                                                   (3)
> cd /TOF                                                (4)
> cd params
> ls
> pwd                                                    (5)                                              
> q                                                      (6)
```

1. flag '-i'  will start ccdbcmd in interactive mode. 

2. 'ls /TOF/params' - the result is exactly the same as in Example 1. 
    One stays in the interactive shell after the execution.

3. 'help' command provides list of commands and how to use each of them

4. executing next commands will reproduce Example 1 step by step. 

5. The same as in posix shell, ccdb interactive mode have the current working directory,
   with relative and absolute pathes. *pwd* command will show the current
   working directory.    

6. to exit interactive mode enter 'q', 'quit' or press ctrl+D

Since ccdb objects have /name/paths and many other things that looks like 
POSIX file system, the commands are very posix-shell-like. 



## Help system 

`ccdb` is designed to be a self descriptive. By using 'help' 'usage' and 'example' commands 
one could get all the commands and how to use them. 

By using 'howto' command one could get tutorials for typical situations. 



## Commands

### Commands consistancy

Command arguments are choosen to be consistant with other commands. Some flags 
and argument formats means the same across all commands. 
What are these flags? There are several types of "objects" in ccdb. Like
directories, variation, run nuber. Some commands may be applied for different objects. 
For example 'info' command may be executed against directory, table or variation
There are unified flags to identify objects for all commands:

*  *-v* - Variation
*  *-t* - Data table
*  *-r* - Run or run-range
*  *-d* - Directory

### Example 6. Info command:
 
      ccdbcmd -i
      > info -v default                                          (1)
	  > info -r all                                              (2)
	  > info -d /TOF                                             (3)
	  > info -t /TOF/params                                      (4)
	  > info /TOF/params                                         (5)

1. Get information about "default" variation
2. Get information about "all" runrange. "all" runrange is [0, infinite_run]
3. Get information about "/TOF" directory.
4. Get information about "/TOF/params" type table
5. By default '*info*' treat non flag argument as a name of a table. 


### Commands overview

This table is printed if one executes "ccdbcmd help"

+----------+-------------------+------------------------------------------------
|(command) | (name)            |   (description):
+----------+-------------------+------------------------------------------------
|  add     |   AddData         |   Add data constants
|  info    |   Info            |   Prints extended information about an object
|  vers    |   Versions        |   Show versions of data for the specified table
|  run     |   CurrentRun      |   gets or sets current working run
|  dump    |   Dump            |   Dumps datat table to a file
|  show    |   Show            |   Shows type table data
|  mkdir   |   MakeDirectory   |   Create directory
|  pwd     |   PrintWorkDir    |   Prints working directory
|  cd      |   ChangeDir       |   Change current directory
|  mktbl   |   MakeTable       |   Create constants type table
|  cat     |   Cat             |   Show assignment data by ID
|  ls      |   List            |   List objects in a given directory
+----------+-------------------+------------------------------------------------

Assuming that user is in interactive mode, one may categorize the commands:


**To navigate directories**

* pwd - prints curent directory
* cd  - switch to specified directory
* ls  - list objects in the directory (wildcards are allowed)
* mkdir - creates directory

#### Example. Directory commands overview:

    > pwd
	> cd /TOF
	> ls
	> mkdir constants
	> ls con*


**Get information about objects**

* info - gets information about objects (use -v -r -d flags), see example 6.
* vers - gets all versions of the table
* cat  - displays values
* dump - same as cat but dumps files to disk
* logs - see logs information

**Manage objects**

* mkdir - creates directory
* mktbl - creates data table
* add - adds data from text file to table
  (variation and runranges are created automatically by add command)

