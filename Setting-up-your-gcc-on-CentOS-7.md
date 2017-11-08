# Compiling oaconvert on a Centos/7 system

Even recent CentOS systems are shipped whith with GCC 4.8.x < the GCC 4.9 required by oaconvert.

It is possible to install GCC 4.9 on a CentOS/7 via the [Devtoolset-3 from SCL](https://www.softwarecollections.org/en/scls/rhscl/devtoolset-3/) and compile oaconvert following this procedure

## 0. Install oaconvert required packages 
Note: On my "minimal system" installation only cmake was missing

`$ sudo yum install cmake`

## 1. Install the package centos-release-scl available in CentOS repository:
`$ sudo yum install centos-release-scl`

## 2. Install the collection:
`$ sudo yum install devtoolset-3`

## 3. Start using software collections:
`$ scl enable devtoolset-3 bash`

## 4. Follow the rest of the [oaconvert/INSTALL](https://github.com/BartVandewoestyne/oaconvert/blob/master/INSTALL) procedure
`$ cmake .`

`$ cd src`

`$ make`

Note:
Feel free to report any success you might have with a more recent version of devtoolset (current version seems to be devtoolset-7)