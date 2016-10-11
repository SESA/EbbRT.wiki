I will document my attempts to build and use EbbRT as of Oct 11, 2016

What I have done so far:

1.  Upgraded my VM to ubuntu 16.04
2.  git clone of EbbRT head
3.  mkdir ebbrt-sysroot
4.  cd ebbrt-sysroot
5.  make -f ../EbbRT/toolchain/Makefile

`g++ -c  -DIN_GCC_FRONTEND -g -O2 -DIN_GCC  -DCROSS_DIRECTORY_STRUCTURE  -fno-exceptions -fno-rtti -fasynchronous-unwind-tables -W -Wall -Wno-narrowing -Wwrite-strings -Wcast-qual -Wmissing-format-attribute -Woverloaded-virtual -pedantic -Wno-long-long -Wno-variadic-macros -Wno-overlength-strings   -DHAVE_CONFIG_H -I. -I. -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/gcc -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/gcc/. -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/gcc/../include -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/gcc/../libcpp/include -I/home/jappavoo/ebbrt-sysroot/build/gcc-build/./gmp -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/gmp -I/home/jappavoo/ebbrt-sysroot/build/gcc-build/./mpfr -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/mpfr -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/mpc/src  -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/gcc/../libdecnumber -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/gcc/../libdecnumber/dpd -I../libdecnumber -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/gcc/../libbacktrace -I/home/jappavoo/ebbrt-sysroot/build/gcc-build/./isl/include -I/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/isl/include  -o cc1plus-checksum.o -MT cc1plus-checksum.o -MMD -MP -MF ./.deps/cc1plus-checksum.TPo cc1plus-checksum.c
g++   -g -O2 -DIN_GCC  -DCROSS_DIRECTORY_STRUCTURE  -fno-exceptions -fno-rtti -fasynchronous-unwind-tables -W -Wall -Wno-narrowing -Wwrite-strings -Wcast-qual -Wmissing-format-attribute -Woverloaded-virtual -pedantic -Wno-long-long -Wno-variadic-macros -Wno-overlength-strings   -DHAVE_CONFIG_H -static-libstdc++ -static-libgcc  -o cc1plus \
      cp/cp-lang.o c-family/stub-objc.o cp/call.o cp/decl.o cp/expr.o cp/pt.o cp/typeck2.o cp/class.o cp/decl2.o cp/error.o cp/lex.o cp/parser.o cp/ptree.o cp/rtti.o cp/typeck.o cp/cvt.o cp/except.o cp/friend.o cp/init.o cp/method.o cp/search.o cp/semantics.o cp/tree.o cp/repo.o cp/dump.o cp/optimize.o cp/mangle.o cp/cp-objcp-common.o cp/name-lookup.o cp/cxx-pretty-print.o cp/cp-cilkplus.o cp/cp-gimplify.o cp/cp-array-notation.o cp/lambda.o cp/vtable-class-hierarchy.o cp/constexpr.o cp/cp-ubsan.o attribs.o incpath.o c-family/c-common.o c-family/c-cppbuiltin.o c-family/c-dump.o c-family/c-format.o c-family/c-gimplify.o c-family/c-lex.o c-family/c-omp.o c-family/c-opts.o c-family/c-pch.o c-family/c-ppoutput.o c-family/c-pragma.o c-family/c-pretty-print.o c-family/c-semantics.o c-family/c-ada-spec.o c-family/c-cilkplus.o c-family/array-notation-common.o c-family/cilk.o c-family/c-ubsan.o i386-c.o default-c.o cc1plus-checksum.o libbackend.a main.o  libcommon-target.a libcommon.a ../libcpp/libcpp.a ../libdecnumber/libdecnumber.a libcommon.a ../libcpp/libcpp.a   ../libbacktrace/.libs/libbacktrace.a ../libiberty/libiberty.a ../libdecnumber/libdecnumber.a  -L/home/jappavoo/ebbrt-sysroot/build/gcc-build/./isl/.libs  -lisl -L/home/jappavoo/ebbrt-sysroot/build/gcc-build/./gmp/.libs -L/home/jappavoo/ebbrt-sysroot/build/gcc-build/./mpfr/.libs -L/home/jappavoo/ebbrt-sysroot/build/gcc-build/./mpc/src/.libs -lmpc -lmpfr -lgmp -rdynamic -ldl  -L../zlib -lz
collect2: error: ld returned 1 exit status
/home/jappavoo/ebbrt-sysroot/src/gcc-5.3.0/gcc/cp/Make-lang.in:99: recipe for target 'cc1plus' failed
make[2]: *** [cc1plus] Error 1
make[2]: Leaving directory '/home/jappavoo/ebbrt-sysroot/build/gcc-build/gcc'
Makefile:4124: recipe for target 'all-gcc' failed
make[1]: *** [all-gcc] Error 2
make[1]: Leaving directory '/home/jappavoo/ebbrt-sysroot/build/gcc-build'
../Work/Projects/SESA/EbbRT/toolchain/Makefile:276: recipe for target 'gcc-build' failed
make: *** [gcc-build] Error 2
jappavoo@ubuntu-dev:~/ebbrt-sysroot$ 
`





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