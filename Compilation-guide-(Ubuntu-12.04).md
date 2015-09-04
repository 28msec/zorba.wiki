This page will guide you to compiling Zorba including all external modules on Ubuntu 12.04.
Purpose of this guide is to build Zorba with all features enabled, rather than building with the least amount of dependencies.

**Check out the source code**
```
sudo apt-get install git
mkdir -p ~/zorba/build
cd ~/zorba
git clone https://github.com/28msec/zorba.git
```

**Install mandatory dependencies**
```
cd ~/zorba/build
sudo apt-get install build-essential cmake libxml2-dev libicu-dev  libxerces-c-dev libcurl4-openssl-dev uuid-dev libxslt-dev
```

**Optional dependencies to rebuild lexer/parser**
```
sudo apt-get install m4
wget http://launchpadlibrarian.net/160037457/bison_3.0.2.dfsg-2_amd64.deb
wget http://launchpadlibrarian.net/160037458/libbison-dev_3.0.2.dfsg-2_amd64.deb
sudo dpkg -i libbison-dev_3.0.2.dfsg-2_amd64.deb bison_3.0.2.dfsg-2_amd64.deb

wget https://launchpad.net/ubuntu/+source/flex/2.5.39-8/+build/6118519/+files/libfl-dev_2.5.39-8_amd64.deb
wget https://launchpad.net/ubuntu/+source/flex/2.5.39-8/+build/6118519/+files/flex_2.5.39-8_amd64.deb
sudo dpkg -i libfl-dev_2.5.39-8_amd64.deb flex_2.5.39-8_amd64.deb
```

**Optional dependencies to rebuild documentation**
```
sudo apt-get install doxygen texlive
```

**Optional dependencies to use a multithreaded testdriver**
```
sudo apt-get install libboost-filesystem-dev
```

**Build**
```
cd ~/zorba/build
cmake -DZORBA_WITH_BIG_INTEGER=ON -DZORBA_XQUERYX:BOOL=1 -DZORBA_TEST_XQUERYX:BOOL=1 -DZORBA_WITH_BIG_INTEGER=1 -DCMAKE_BUILD_TYPE=Release -DZORBA_TEST_PLAN_SERIALIZATION:BOOL=1 -DZORBATEST_USE_MT_XQTS:BOOL=1 ~/zorba/zorba
```