####ROUGH DRAFT:

This tutorial will guide you through the steps of building and deploying the `hello-world` EbbRT application. The application exists in two parts: 1) a standard Linux application that links in the __hosted__ (Linux-compatible) EbbRT library, and 2) a bootable __native__ `elf` image that built using our toolchain and can be run within a `kvm-qemu` virtual machine environment. 

The build consists of three parts:
1. Build the EbbRT toolchain and __native__ EbbRT libraries. 
2. Build the __hosted__ EbbRT library for Linux.
3. Build the front and back-end of the `hello-world` application. 

We primarily use **make** and **cmake** to build the EbbRT libraries and applications

### System Requirements
* >= capnproto 0.4.0 
* >= cmake 2.8.12
* >= docker 1.12.0
* >= gcc 5.2.0
* >= libboost 1.54.0 (coroutine and filesystem libraries)
* >= tbb 4.2.0 
* >= m4 1.4.17
* >= texinfo 5.2.0

Install all the required packages (except docker, see below) on Ubunutu 16.04 with the following command:
```
$ apt-get build-essential m4 texinfo cmake libboost-coroutine-dev libboost-dev libboost-filesystem-dev libtbb-dev capnproto libcapnp-dev
```
Instruction for installing docker on Ubuntu 16.04 are available here: https://docs.docker.com/engine/installation/linux/ubuntulinux/

## Part 1. Build EbbRT toolchain
This step will build the complete toolchain and __native__ EbbRT library. Once build, the binaries and headers are installed to a user-defined `sysroot` directory. 

Caution, if not run in parallel it's likely to take a very long time to build our customized GNU toolchain and all libraries dependencies. Furthermore, the build and install files will consume a few gigs of disk space. For specifics, see the build stats page on the github repo wiki.

Tip: With `make` command include the '-j' flag to specify a parallel build. 

The default `make` of the toolchain will build (with optimizations) and install the toolchain within the working directory.
```
$ make -f $EBBRT_SRCDIR/toolchain/Makefile
```

You can also specify the sysroot install directory, or enable debug build, as follows:
```
$ make -f $EBBRT_SRCDIR/toolchain/Makefile DEBUG=1 
$ make -f $EBBRT_SRCDIR/toolchain/Makefile SYSROOT=$NATIVE_INSTALL_DIR 
```


## Building EbbRT hosted library 
The `CMakeLists.txt` file is located in `~/EbbRT/src`. To specify the install directory use the CMAKE_INSTALL_PATH variable. 
```
$ cmake -DCMAKE_INSTALL_PREFIX=~/hosted ~/EbbRT/src
$ make install
```

## Building EbbRT application
Two builds are required for the application, one for the Linux front-end, and a cross-compilation for the EbbRT native runtime. 

#### native build cross-compile
```
$ cd ~/EbbRT/apps/hello-world
$ mkdir native 
$ cd native
$ cmake -DCMAKE_TOOLCHAIN_FILE=~/EbbRT/src/misc/ebbrt.cmake -DCMAKE_PREFIX_PATH=~/native_install/
$ make
```

#### hosted application build
```
$ cd ~/EbbRT/apps/hello-world
$ mkdir hosted 
$ cd hosted
$ cmake -DCMAKE_PREFIX_PATH=~/native_hosted/
$ make
```

#### build both
```
$ cd ~/EbbRT/apps/hello-world
$ export EBBRT_SYSROOT=~/native_install
$ export CMAKE_PREFIX_PATH=~/hosted 
$ make -j
```


***


I will document my attempts to build and use EbbRT as of Oct 20, 2016.

Hardware : 4 core Dell Laptop -- Latitude 14 3000 Series (3450) 


```
CPUINFO 
vendor_id	: GenuineIntel
cpu family	: 6
model		: 61
model name	: Intel(R) Core(TM) i3-5005U CPU @ 2.00GHz
stepping	: 4
microcode	: 0x1d
cpu MHz		: 800.156
cache size	: 3072 KB
fpu		: yes
fpu_exception	: yes
cpuid level	: 20
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc aperfmperf eagerfpu pni pclmulqdq dtes64 monitor ds_cpl vmx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch epb intel_pt tpr_shadow vnmi flexpriority ept vpid fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid rdseed adx smap xsaveopt dtherm arat pln pts
bugs		

```


---
Preqs

0.  install ubuntu 16.04 then: ``sudo apt-get update; sudo apt-get upgrade``
1.  install linux toolchain requirements for building EbbRT: ``sudo apt-get build-essential m4 texinfo cmake`` 
2.  install external libraries that EbbRT uses: ``sudo apt-get install libboost-coroutine-dev libboost-dev libboost-filesystem-dev libtbb-dev capnproto libcapnp-dev``
3.  install docker as per instructions here https://docs.docker.com/engine/installation/linux/ubuntulinux/
4.  add an ebbrtdev user: ``sudo adduser ebbrtdev; sudo adduser ebbrtdev sudo``
5.  authorize ebbrtdev to launch docker containers: ``sudo groupadd docker; sudo usermod -aG docker ebbrtdev``
6.  login as ebbrtdev: ``su - ebbrtdev``
7.  Get EbbRT source: ``git clone --recursive https://github.com/SESA/EbbRT.git``

---

Use EbbRT source checkout to build an install of EbbRT -- these instructions assume you put EbbRT in your home dir eg. $HOME/EbbRT. Below assumes the user is the ebbrtdev user from the above prerequisite steps.
 
1.  create a directory for building and install EbbRT: ``mkdir $HOME/ebbrt-sysroot``
2.  build the EbbRT toolchain (this includes the native/baremetal EbbRT library): ``cd $HOME/ebbrt-sysroot; make -f ../EbbRT/toolchain/Makefile`` 

Build and install the EbbRT hosted libraries

4. ``mkdir $HOME/ebbrt-sysroot/hosted``
5. ``cd $HOME/EbbRT/hosted; cmake -DCMAKE_INSTALL_PREFIX=$HOME/ebbrt-sysroot/hosted``
6. ``cd $HOME/EbbRT/hosted; make install``

----

Build and test the helloworld app that is distributed with the EbbRT source

1. setup: ``ln -s $HOME/EbbRT/apps $HOME/ebbrt-apps``
2. build the app: ``cd $HOME/ebbrt-apps/helloworld; EBBRT_SYSROOT=$HOME/ebbrt-sysroot/sysroot CMAKE_PREFIX_PATH=$HOME/ebbrt-sysroot/hosted make -j``
 
```
# during build you will see several of the following messages  THIS IS NORMAL
System is unknown to cmake, create:
Platform/EbbRT to use this system, please send your config file to cmake@www.cmake.org so it can be added to cmake
```

This should compete leaving you with binaries for helloworld both frontend and backend

---

Running the app

$ $HOME/ebbrt-apps/helloworld/Release/helloworld

'''

ebbrtdev@dev:~$ $HOME/ebbrt-apps/helloworld/Release/helloworld
exec: docker network create 1476983508
exec: docker network inspect --format='{{range .IPAM.Config}}{{.Gateway}}{{end}}' 4679217d184aa537981032f7dc20a84abb3092c7af391764df8c3dee1e491994
Network Details:
| network: 4679217d184a
| listening on: 172.19.0.1:40597
exec: docker run -d  --expose 1234 -td -P --cap-add NET_ADMIN --device  /dev/kvm:/dev/kvm --device /dev/net/tun:/dev/net/tun --device /dev/vhost-net:/dev/vhost-net --net=4679217d184aa537981032f7dc20a84abb3092c7af391764df8c3dee1e491994 -e VM_MEM=2G -e VM_CPU=2 -e VM_WAIT=true --cidfile=/tmp/5676-b48c-2a8b-2c2b  ebbrt/kvm-qemu:debug  --gdb tcp:0.0.0.0:1234   -kernel /root/img.elf -append "host_addr=2886926337;host_port=40597;allocid=0"
exec: docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' 43a31a251a281a4f0bcbb249c0c68b0e22f3132f2d8e824345f5f08af74da25d
exec: /bin/sh -c "docker port 43a31a251a281a4f0bcbb249c0c68b0e22f3132f2d8e824345f5f08af74da25d | grep 1234 | cut -d ':' -f 2"
exec: ping -c 1 -w 30 172.19.0.2
exec: scp -q -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no /home/ebbrtdev/ebbrt-apps/helloworld/Release/bm/helloworld.elf32 root@172.19.0.2:/root/img.elf
exec: docker exec -dt 43a31a251a281a4f0bcbb249c0c68b0e22f3132f2d8e824345f5f08af74da25d touch /tmp/signal
Node Allocation Details: 
| gdb: 172.19.0.2:1234
| gdb(local): localhost:32770
| container: 43a31a251a28
172.19.0.253: Hello World
^CRemoving container 43a31a251a28
exec: docker stop 43a31a251a281a4f0bcbb249c0c68b0e22f3132f2d8e824345f5f08af74da25d
exec: docker rm -f 43a31a251a281a4f0bcbb249c0c68b0e22f3132f2d8e824345f5f08af74da25d
Removing network 4679217d184a
exec: docker network rm 4679217d184aa537981032f7dc20a84abb3092c7af391764df8c3dee1e491994
'''

You might see additional stuff going on as dock downloads various default container images the first time.
Eventually however you should see it launch the helloworld app.  You will need to ctrl-c to end the application.