* [Quick start](#quick-start)
* [Environment](#environment)
* [C++ API](#c-api)
* [MySQL](#mysql)
* [Test the installation](#test-the-installation)
* [Distribution specific](#distribution-specific)


##Quick start

CCDB consist of several packages, which provide APIs for different languages. Usually one doesn't need every CCDB feature installed. 

The ```ccdb``` command starts the main tool for CCDB management. It is written in pure python. To use the ```ccdb``` command, you have to get the ccdb source code and setup your environment. Installation looks like this:

```bash
git clone git@github.com:JeffersonLab/ccdb.git ccdb
source ccdb/environment.bash

#That's it! Check that it works
ccdb -i
```

Here the ```environment.bash``` script sets the ***CCDB_HOME*** environment variable and adds appropriate CCDB-related directories to ***PATH***, ***LD_LIBRARY_PATH***, and ***PYTHONPATH*** to help with use of the C++ and Python APIs. 

To build **APIs:**
* The C++ API is built by running ```$CCDB_HOME/scons``` (not ```scons install```). Adding the flag ```with-mysql=false``` makes scons build the C++ API with SQLite support only.
* The Python API is ready right away.
* The Java API ready to use without compilation. One needs to add the ccdb.jar file that is in ```java``` directory.

The following chapters describe the details. 

<br><br>
Environment
-----------


One must have the CCDB_HOME variable pointing to the root directory of the CCDB package.

#### Automatic environment setup

You can run the script located in the root directory of CCDB:

```bash
     source environment.bash
```

The script determines its own path and sets up all path variables to run and link the ccdb.

#### Manual environment setup

CODE FOR .bashrc:

```bash
    #set CCDB environment
    export CCDB_HOME=/path/to/ccdb/home/directory

    export LD_LIBRARY_PATH="$CCDB_HOME/lib":$LD_LIBRARY_PATH
    export PYTHONPATH="$CCDB_HOME/python":$PYTHONPATH
    export PATH="$CCDB_HOME/bin":$
```

<br><br>
C++ API
-------

The C++ API is provided by the ccdb library. 
 
There two configurations to choose from when building CCDB:
1. With SQLite and MySQL support (default)
2. With SQLite support only. 
 
MySQL, a fully-functional database system, was envisioned in the original design, and MySQL+SQLite is used by default. The SQLite-only version has the advantage that it does not depend on any other software packages with the exception of pthread.
 
1. To compile CCDB with the default configuration:

```bash
    cd $CCDB_HOME
    scons
```    


2. To compile CCDB with SQLite support only (no MySQL dependencies).

```bash
    cd $CCDB_HOME
    scons with-mysql=false
```
<!--- got to here --->

<br><br>
MySQL
-----
 
 (!) SKIP this step if you are NOT going to install and develop MySQL CCDB 
     database on Your computer. 
    
 (!) One should definitely skip this step if CCDB is compiled without MySQL support
 

 If You would like to install database on the local machine, you need to create
 a database (by default it is ment to be called ccdb). 
 mysql script $CCDB_HOME/sql/ccdb.mysql.sql generates schema for you. 
 MySQL-Workbench project with mysql schema is located in the same directory. 

```
mysql -u root -p <$CCDB_HOME/sql/ccdb.mysql.sql
```
 
 By default CCDB tries to connect by using 'ccdb_user' user name with no password 
 So one might whant to create such user. 
 
 To create the user for development purposes use sql command like this

```
     mysql -u root -p 
     CREATE USER ccdb_user;
     GRANT ALL PRIVILEGES ON ccdb.* TO 'ccdb_user'@'localhost';
     exit;
```

 Adjust mysql configuration *max_allowed_packet* for bigger value i.e 32M in order
to be able to get large data tables from CCDB, set <br/>```max_allowed_packet=32M```<br/>
to [mysqld] section of /etc/my.cnf
  
  if you don't have /etc/my.cnf in your system yet, create one and add [mysqld] in the 
  beginning.


<br><br> 
Test the installation
---------------------

 To test CCDB installed correctly one might run CCDB unit tests

```
     . $CCDB_HOME/bin/test_ccdb_lib
     . $CCDB_HOME/bin/test_ccdb_python
```
You should see ccdb unit test running and successfully complete.


To test python is working you may run ccdbcmd 

```
     ccdb -i
```
interactive ccdb shell should be started

 In order to log changes it is HIGHLY desirable to let CCDB know yout CUE user
 name. If your CUE user is not the same as $USER variable, please define
 CCDB_USER environment variable as your CUE username.
 
INCERT INTO .bashrc:
```bash
     export CCDB_USER=<your CUE login>
```
 
Instructions of building website is in $CCDB_HOME/web/install.txt



<br><br>
Distribution specific
---------------------

### Fedora

The packages needed to compile CCDB for Fedora:
(Tested on Fedora 14, Fedora 15, RHEL 6)

```
     yum install scons mysql-server mysql-devel python-devel
```

If you haven't configured mysql server:

```
     service mysqld start
     mysqladmin -u root -h password 'your-password'
```


### Ubuntu

The packages needed to compile CCDB for Ubuntu:
(tested on ubuntu 11.10, mint 12)

RUN CODE:
```
	 apt-get install mysql-server scons libmysqlclient-dev
```
