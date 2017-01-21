```
edit /etc/yum.repos.d/CentOS-Debuginfo.repo
# change enabled=1

yum install yum-utils centos-release-scl-rh
yum install devtoolset-3-gcc devtoolset-3-gcc-c++ 

debuginfo-install libgcc-4.8.5-11.el7.x86_64 libstdc++-4.8.5-11.el7.x86_64

scl enable devtoolset-3 bash
```