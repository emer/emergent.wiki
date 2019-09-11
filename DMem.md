DMem = distributed memory.  Used to use MPI in C++ version.

We have very limited needs (sharing DWt values basically, and sync'ing trial-level logs), and just doing direct communication over ports might be simpler, but there are various options out there of go wrapped around mpi.

Bill Broadley sent me these links:
* https://github.com/cpmech/gosl/mpi -- Bill used for simple test case and it worked.

Here's a set of random go bindings I found:
* https://github.com/yoo/go-mpi
* https://github.com/marcusthierfelder/mpi
* https://github.com/JohannWeging/go-mpi

Even a from scratch implementation:
* https://github.com/btracey/mpi

Also a few libraries for using infiniband directly:
* https://github.com/Mellanox/rdmamap
* https://github.com/jsgilmore/ib
* https://github.com/Mellanox/libvma
