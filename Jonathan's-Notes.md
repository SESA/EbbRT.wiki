I will document my attempts to build and use EbbRT as of Oct 11, 2016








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