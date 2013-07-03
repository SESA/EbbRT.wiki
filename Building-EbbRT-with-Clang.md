# Linux
`CFLAGS="-no-integrated-as" CC=~/usr/local/tmp/bin/clang CXX=~/usr/local/tmp/bin/clang++ \
../../EbbRT/configure`

# Baremetal
`LDFLAGS="-target x86_64-pc-ebbrt" CPPFLAGS="-target x86_64-pc-ebbrt \
-isystem /usr/local/x86_64-pc-ebbrt/include -isystem /usr/local/x86_64-pc-ebbrt/include/c++/4.7.1 \
-isystem /usr/local/x86_64-pc-ebbrt/include/c++/4.7.1/x86_64-pc-ebbrt -U__linux__ -D__ebbrt__" \
CFLAGS="-no-integrated-as" CC=~/usr/local/tmp/bin/clang CXX=~/usr/local/tmp/bin/clang++ \
../../EbbRT/configure --host=x86_64-pc-ebbrt --enable-baremetal`
