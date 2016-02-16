# how to install proj.4 manually !# 

if you are on a linux 
fedora :+1: make sure you make this command onthe terminal  
yum install gdal.x86_64 gdal-devel.x86_64 gdal-libs.x86_64
yum install proj.x86_64 proj-devel.x86_64
yum install proj-epsg.x86_64 proj-nad.x86_64
ubuntu :+1: sudo apt-get install libgdal1-dev libproj-dev , will do the job

Then  download proj.4.9 from https://github.com/OSGeo/proj.4
run ./autogen.sh
./configure --prefix=/usr/share (on a fedora )
make 
make install 
All is well , you are good to go