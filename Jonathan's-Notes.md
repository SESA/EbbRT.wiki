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

5. ln -s $HOME/EbbRT/apps $HOME/ebbrt-apps
6. cd ~/ebbrt-apps/helloworld; EBBRT_SYSROOT=$HOME/ebbrt-sysroot/sysroot CMAKE_PREFIX_PATH=$HOME/ebbrt-sysroot/hosted make -j
 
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


