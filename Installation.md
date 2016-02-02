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

#That is it! Check that it works
ccdb -i
```

Here the ```environment.bash``` script sets the ***CCDB_HOME*** environment variable and adds appropriate CCDB-related directories to PATH, LD_LIBRARY_PATH and PYTHONPATH enabling use of the C++ and Python APIs. 

<!--- got to here --->

To build **APIs:**
* C++ API is built by running ```$CCDB_HOME/scons``` (no ```scons install``` for CCDB). Adding flag ```with-mysql=false``` makes scons to build C++ API with SQLite support only.
* Python API is ready right away
* Java API comes ready without compiling. One needs to add ccdb.jar that is in ```java``` directory

Below chapters describe all above in details. 


<br><br>
Environment
-----------


One must have CCDB_HOME variable pointing to the root of CCDB package.

#### Automatic environment setup

You can run script located at root of CCDB:

```bash
     source environment.bash
```

The script determines it's path and setups all paths to run and link ccdb.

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

The C++ API is provided as ccdb library. 
 
There two options of building CCDB:
1. With SQLite and MySQL support (default)
2. With SQLite support only. 
 
Since MySql is supposed to be a main central database, MySQL+SQLite is used by default. However compiling SQLite only version doesn't require any dependencies except pthread.
 
1. To compile CCDB by default:

```bash
    cd $CCDB_HOME
    scons
```    


2. To compile CCDB with no MySQL dependencies and SQLite support only

```bash
    cd $CCDB_HOME
    scons with-mysql=false
```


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
to be able to get large data tables from the CCDB, set <br/>```max_allowed_packet=32M```<br/>
to [mysqld] section of /etc/my.cnf
  
  if you don't have /etc/my.cnf in your system yet, create one and add [mysqld] in the 
  beginning.


<br><br> 
Test the installation
---------------------

 To test the CCDB installed correctly one might run CCDB unit tests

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
