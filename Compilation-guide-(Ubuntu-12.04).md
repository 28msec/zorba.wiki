This page will guide you to compiling Zorba including all external modules on Ubuntu 12.04/14.04/15.04.
Purpose of this guide is to build Zorba with all features enabled, rather than building with the least amount of dependencies.

## Checking out the source code (Ubuntu 12.04/14.04/15.04)
```
sudo apt-get install git
mkdir -p ~/zorba/build
cd ~/zorba
git clone https://github.com/28msec/zorba.git
```

### Installing dependencies for Zorba (Ubuntu 12.04/14.04/15.04)
```
cd ~/zorba/build
sudo apt-get install build-essential cmake libxml2-dev libicu-dev  libxerces-c-dev libcurl4-openssl-dev uuid-dev libxslt-dev
```

### Installing optional dependencies to rebuild lexer/parser (Ubuntu 12.04)
```
sudo apt-get install m4
wget http://launchpadlibrarian.net/160037457/bison_3.0.2.dfsg-2_amd64.deb
wget http://launchpadlibrarian.net/160037458/libbison-dev_3.0.2.dfsg-2_amd64.deb
sudo dpkg -i libbison-dev_3.0.2.dfsg-2_amd64.deb bison_3.0.2.dfsg-2_amd64.deb

wget https://launchpad.net/ubuntu/+source/flex/2.5.39-8/+build/6118519/+files/libfl-dev_2.5.39-8_amd64.deb
wget https://launchpad.net/ubuntu/+source/flex/2.5.39-8/+build/6118519/+files/flex_2.5.39-8_amd64.deb
sudo dpkg -i libfl-dev_2.5.39-8_amd64.deb flex_2.5.39-8_amd64.deb
```
### Installing optional dependencies to rebuild lexer/parser (Ubuntu 14.04/15.04)
```
sudo apt-get install libbison-dev libfl-dev flex
```

### To rebuild documentation (Ubuntu 12.04/14.04/15.04)
```
sudo apt-get install doxygen
```

### To use a multithreaded-testdriver (Ubuntu 12.04/14.04/15.04)
```
sudo apt-get install libboost-filesystem-dev
```
