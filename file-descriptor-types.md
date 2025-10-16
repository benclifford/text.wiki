I keep finding different types of file descriptor usable in the linux kernel and have not seen a single page writing them down.

so here are a few types:

```
files

- including device style files. see $ git grep 'struct file_operations' for a few *thousand*. example: /dev/kvm with a lot of kvm-specific IOCTLs

directories - for use with openat(2) and other *at syscalls. and inside getdents64. see dirfd for one way of getting one.
O_PATH fds - "  to indicate a location in the filesystem tree and to perform operations that act purely at the file descriptor level." - option to open()

berkeley sockets
shared memory - shm_open
shared memory - memfd_create
pipes
inotify
eventfd
signalfd
timerfd
epoll
pidfd
ebpf map
ebpf program
ebpf link
ebpf iterator
ebpf token
perf_event
userfaultfd
io_uring
various namespace fds from /proc/$pid/ns/*
O_PATH path references (option to `open`)
kvm - system, vm, vcpu, devices
O_PATH path references (option to `open`)

fsopen
fsmount -- these two fs* calls don't have man pages, but there are various articles about them. here's one: https://brauner.io/2023/02/28/mounting-into-mount-namespaces.html
```

userland:
zmq - that library can return fds using OS specific (eg eventfd) fd type but also needs library specific interactions to happen, not specificlaly eventfd interactions - so it's a "userland type"?
