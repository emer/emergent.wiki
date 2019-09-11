DMem = distributed memory.  Used to use MPI in C++ version.

We have very limited needs (sharing DWt values basically, and sync'ing trial-level logs), and just doing direct communication over ports might be faster, but there are various options out there of go wrapped around mpi.  Probably just start with one of the wrappers since it is the devil we know, and then see about doing something more direct later.

Bill Broadley sent me these links:
* https://github.com/cpmech/gosl -- https://github.com/cpmech/gosl/tree/master/mpi -- Bill used for simple test case and it worked.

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

Some discussion:
https://groups.google.com/forum/#!topic/golang-nuts/t7Vjpfu0sjQ
