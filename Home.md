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
1. condor can be installed using apt-get
2. but needs extra configurations (https://htcondor.readthedocs.io/en/stable/admin-manual/installation-startup-shutdown-reconfiguration.html)
3. need run condor_init to populate dirs ike /var/log/condor, from [this mail](https://lists.cs.wisc.edu/archive/htcondor-users/2007-October/msg00286.shtml)
4. still has problem start conda_master.. see here for [user managerment (nonroot)](https://htcondor.readthedocs.io/en/stable/admin-manual/security.html#user-accounts-in-htcondor-on-unix-platforms)
5. Can take a more look at a more recent post at https://htcondor-wiki.cs.wisc.edu/index.cgi/wiki?p=TestingCondorOnLinux