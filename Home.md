Welcome to the pegasus wiki!

#### install:
1. install condor (ubuntu 18.04)
```
sudo apt-get install htcondor
```
2. install pegasus
```
sudo apt-get install python-setuptools asciidoc fop lintian debhelper 
export PEGASUS_BUILD_R_MODULES=0
ant dist-release
```
* gallery of example workflows and run summary. (https://pegasus.isi.edu/workflow_gallery/)
* https://pegasus.isi.edu/documentation/webinars/#collapse1800
* need to run pegasus-init with python2, following instructions from https://pegasus.isi.edu/documentation/tutorial_wf_generation.php
* Path setup: (https://pegasus.isi.edu/documentation/env.php)
```
export PATH=$HOME/Workspace/pegasus/dist/pegasus-4.9.2/bin/:$PATH
export PYTHONPATH=`pegasus-config --python`
export PERL5LIB=`pegasus-config --perl`                                                                                                                                                                                                      
export CLASSPATH=`pegasus-config --classpath`
```

#### htcondor

*. Can take a more look at a more recent post at https://htcondor-wiki.cs.wisc.edu/index.cgi/wiki?p=TestingCondorOnLinux
  ```
sudo apt-get install \
    cmake \
    automake \
    perl \
    gcc \
    libicu-dev \
    libboost-all-dev \
    libpcre3-dev \
    libkeyutils-dev \
    libkrb5-dev \
    libssl-dev \
    uuid-dev \
    libxml2-dev \
    libpam-dev \
    zlibc \
    libltdl-dev \
    libtool \
    byacc \
    libcurl3-dev \
    libarchive-tar-perl \
    libexpat-dev \
    python-dev \
    bison \
    flex \
    libnss3-dev \
    libc-ares-dev \
    libldap-dev
  ```
* then follow instructions from here (https://htcondor-wiki.cs.wisc.edu/index.cgi/wiki?p=TestingCondorOnLinux)
* some output
```
Condor has been installed into:
    /home/lifen/software/condor

Configured condor using these configuration files:
  global: /home/lifen/software/condor/etc/condor_config
  local:  /home/lifen/software/condor/condor_config.local

In order for Condor to work properly you must set your CONDOR_CONFIG
environment variable to point to your Condor configuration file:
/home/lifen/software/condor/etc/condor_config before running Condor
commands/daemons.
Created scripts which can be sourced by users to setup their
Condor environment variables.  These are:
   sh: /home/lifen/software/condor/condor.sh
  csh: /home/lifen/software/condor/condor.csh
```
* apart from the condor environment variable,also needs pegasus path: 
```
export PATH=$HOME/Workspace/pegasus/dist/pegasus-4.9.2/bin/:$PATH
```
* "condor/config" as PRIV_UNKNOWN"
Solution: mkdir /home/lifen/software/condor/config

#### Problems with apt-get install htcondor (deprecated):
1. condor can be installed using apt-get
2. but needs extra configurations (https://htcondor.readthedocs.io/en/stable/admin-manual/installation-startup-shutdown-reconfiguration.html)
3. need run condor_init to populate dirs ike /var/log/condor, from [this mail](https://lists.cs.wisc.edu/archive/htcondor-users/2007-October/msg00286.shtml)
4. still has problem start conda_master.. see here for [user managerment (nonroot)](https://htcondor.readthedocs.io/en/stable/admin-manual/security.html#user-accounts-in-htcondor-on-unix-platforms)
   