This page will guide you to compiling Zorba including all external modules on Ubuntu 14.04/15.04.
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
sudo apt-get install libbison-dev libfl-dev flex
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