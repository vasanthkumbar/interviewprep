# OS Basics (Process, Memory, Disk, Networking, CPU)

## 1. Process vs Thread
```
Process: independent running program (own memory space)
├── Each container = a process. Can't see other processes' memory.
Thread: lightweight unit WITHIN a process (shares memory)
├── Web server handles 100 requests = 100 threads, 1 process.

Multi-process: isolation (one crashes, others fine). More memory.
Multi-thread: efficient (shared memory). One crashes = whole process dies.
Container = isolated process. Pod = one or more containers.
```

## 2. Memory (RAM, Swap, Virtual)
```
RAM: physical memory. Fast. Limited.
Virtual memory: OS gives each process its own memory space (isolation).
Swap: RAM full → OS moves cold data to disk (slow). System degrades.
OOM: RAM + swap full → OS kills process. Exit code 137 in containers.

K8s: memory LIMITS prevent one pod eating all RAM.
Rule: if swapping, need more RAM or fix memory leak.
```

## 3. File System + Disk I/O
```
Everything in Linux = a file (config, devices, pipes, sockets).
I/O bottleneck: disk is slowest (ms vs RAM ns).
IOPS: operations/sec. EBS gp3 = 3000 baseline.
Throughput: MB/s.
Page cache: OS caches recently read files in RAM. Avoids disk.
SSD > HDD. RAM > SSD. Cache in memory whenever possible.
```

## 4. Networking (OS Perspective)
```
Socket: endpoint for communication (IP + port). App opens socket to send/receive.
Port: OS delivers packet to correct process by port number.
File descriptors: OS treats connections as files. Each socket = FD.
ulimit: max open files/connections (default 1024, increase for servers).
Hit ulimit: "too many open files" → new connections fail.
TIME_WAIT: closed connections linger. Many short connections = port exhaustion.
Fix: connection pooling, keep-alive.
```

## 5. CPU + Scheduling
```
Cores: how many things run truly simultaneously.
Scheduler: OS decides which process gets CPU time.
Context switch: pause one, run another (~microseconds cost).
Load average: processes waiting for CPU. Load > cores = overloaded.
CPU steal (cloud): other tenants consuming your CPU. High = noisy neighbor.
Rule: sustained 80%+ CPU = scale out or scale up.
```
