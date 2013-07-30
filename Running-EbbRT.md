###Setup VDE Switch 
sudo vde_switch -tap tap0 -s /tmp/vde_switch0

###Running Bare-metal Hello Remote 
sudo qemu-system-x86_64 -nographic -net nic,model=virtio -net vde,sock=/tmp/vde_switch0 src/app/HelloRemote/HelloRemote.iso


### Cetus 
../../EbbRT/configure CC=/home/projects/llvm/mpi/bgclang/bin/mpiclang CFLAGS="-g -O0"    CXX=/home/projects/llvm/mpi/bgclang/bin/mpiclang++11

### KH-Util
mkdir build  
../EbbRT/util/kh/setup # this will autoconfigure & build x86_64 linux and ebbrt targets
./makeapp HelloRemote # build app for x86_64 linux and ebbrt
./runapp HelloRemote # run HelloRemote app frontend and backend 
