###Setup VDE Switch 
sudo vde_switch -tap tap0 -s /tmp/vde_switch0

###Running Bare-metal Hello Remote 
sudo qemu-system-x86_64 -nographic -net nic,model=virtio -net vde,sock=/tmp/vde_switch0 src/app/HelloRemote/HelloRemote.iso


### Cetus 
../../EbbRT/configure CC=/home/projects/llvm/mpi/bgclang/bin/mpiclang CFLAGS="-g -O0"    CXX=/home/projects/llvm/mpi/bgclang/bin/mpiclang++11

### KH-Util
Kittyhawk utility for x86_64 using qemu-kvm.  
## Setup
mkdir build
cd build    
~/sesa/EbbRT/util/kh/setup ~/sesa/EbbRT # setup the kh envoirnment, EbbRT source is the first argument  
source ./loadenv  
./makeapp HelloWorld  
./runapp HelloWorld 10 # run HelloWorld across 10 bare-metal nodes

