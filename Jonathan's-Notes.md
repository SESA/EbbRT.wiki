I will document my attempts to build and use EbbRT as of Oct 11, 2016

What I have done so far:
---

Preqs

0.  install ubuntu 16.04 then: sudo apt-get update; sudo apt-get upgrade
1.  sudo apt-get build-essential m4
2.  sudo apt-get install texinfo
3.  sudo apt-get install cmake
4.  sudo apt-get install libboost-coroutine-dev libboost-dev libboost-filesystem-dev libtbb-dev capnproto libcapnp-dev
5.  install docker as per instructions here https://docs.docker.com/engine/installation/linux/ubuntulinux/
6.  sudo adduser ebbrtdev; sudo adduser ebbrtdev sudo
7.  authorize ebbrtdev to launch docker containers: sudo groupadd docker; sudo usermod -aG docker ebbrtdev
8.  git clone --recursive https://github.com/SESA/EbbRT.git


---

From here on we are attempting and EbbRT tool and base library build then will move on to app

1.  mkdir ebbrt-sysroot
2.  cd ebbrt-sysroot
3.  make -f ../EbbRT/toolchain/Makefile # failed missing texinfo, cmake, external EbbRT submodules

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