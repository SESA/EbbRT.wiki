I will document my attempts to build and use EbbRT as of Oct 11, 2016

What I have done so far:
---

Preqs

0.  Upgraded my VM to ubuntu 16.04
1.  git clone --recursive git@github.com:SESA/EbbRT.git
2.  apt-get install texinfo
3.  apt-get install cmake
4.  apt-get install libboost-coroutine-dev libboost-dev libboost-filesystem-dev libtbb-dev capnproto libcapnp-dev
5.  install docker as per instructions here https://docs.docker.com/engine/installation/linux/ubuntulinux/
6.  authorize your user to create docker networks and containers -- add user to docker group


---

From here on we are attempting and EbbRT tool and base library build then will move on to app

1.  git clone of EbbRT head
2.  mkdir ebbrt-sysroot
3.  cd ebbrt-sysroot
4.  make -f ../EbbRT/toolchain/Makefile # failed missing texinfo, cmake, external EbbRT submodules

----

install EbbRT for the source
1.  mkdir $HOME/ebbrt-sysroot/hosted
2. cd $HOME/EbbRT/hosted; cmake -DCMAKE_INSTALL_PREFIX=$HOME/ebbrt-sysroot/hosted
3. cd $HOME/EbbRT/hosted; make install

----
moving on to apps

5. ln -s Work/Projects/SESA/EbbRT $HOME/EbbRT
6. ln -s $HOME/EbbRT/apps $HOME/ebbrt-apps
7. cd ~/ebbrt-apps/helloworld; EBBRT_SYSROOT=$HOME/ebbrt-sysroot/sysroot CMAKE_PREFIX_PATH=$HOME/ebbrt-sysroot/hosted make  
```
# resulted in several of the following messages THIS IS NORMAL
System is unknown to cmake, create:
Platform/EbbRT to use this system, please send your config file to cmake@www.cmake.org so it can be added to cmake
```

This should compete leaving you with binaries for helloworld both frontend and backend

---

Running the app

$ $HOME/ebbrt-apps/helloworld/Release/helloworld

'''
  failed due to lack of docker
'''
---

**Toolchain Build Disk Usage**

Space required for the source, build and sysroot files:
```
jmcadden@kd-sesa:sysroot $ du -sh default/*
4.1G	default/Debug
3.8G	default/Release
jmcadden@kd-sesa:sysroot $ du -sh default/Debug/*
2.1G	default/Debug/build
14M	 default/Debug/deps
1.3G	default/Debug/src
771M	default/Debug/usr
jmcadden@kd-sesa:sysroot $ du -sh default/Release/*
1.9G	default/Release/build
14M	default/Release/deps
1.3G	default/Release/src
648M	default/Release/usr
```


***
Jim: Here's some commands which you may find helpful

**Build & install hosted library**
```
cd ~/EbbRT/hosted
mkdir usr
cmake -DCMAKE_INSTALL_PREFIX=${PWD}/usr
make install
```

**Build toolchain & install sysroot (w/ options)**
```
make -C ~/EbbRT/toolchain CMAKE_OPT='-DCMAKE_BUILD_TYPE=Release -D__EBBRT_ENABLE_DISTRIBUTED_RUNTIME__=OFF'
```

**Build toolchain & install sysroot in CWD**
```
make -j -f ~/EbbRT/toolchain/Makefile SYSROOT=${PWD}
```

**Build helloworld**
```
export EBBRT_SYSROOT= ~/EbbRT/toolchain/sysroot
export CMAKE_PREFIX_PATH= ~/EbbRT/hosted/usr
cd ~/EbbRT/apps/helloworld
make -j
```