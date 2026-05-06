一、实验内容说明

完成层级：第一层（机制观察）

完成的任务：
1. 系统调用路径跟踪 - 修改 kernel/syscall.c 和 kernel/sysfile.c，在 syscall() 和 sys_write() 中添加 printf 输出
2. 调度过程观察 - 修改 kernel/proc.c，在 scheduler() 的 swtch() 前后添加进程切换日志
3. 内存分配观察 - 修改 kernel/kalloc.c，在 kalloc() 中添加页分配地址记录


二、实现过程及实验运行截图

以任务1（系统调用路径跟踪）为例说明实现过程：

1. 打开 kernel/syscall.c，在 syscall() 函数中添加：
   printf("[KERNEL] enter syscall, num=%d, pid=%d\n", num, p->pid);

2. 打开 kernel/sysfile.c，在 sys_write() 函数开头添加：
   printf("[KERNEL] sys_write invoked, pid=%d\n", myproc()->pid);

3. 重新编译运行：make clean && make qemu

运行截图：

图1：启动时的内存分配日志（见附件截图1.png）
图2：调度切换日志（见附件截图2.png）
图3：ls 命令执行时的系统调用日志（见附件截图3.png）
图4：echo hello 命令执行时的系统调用日志（见附件截图4.png）


三、遇到的问题及解决方法

1. 问题：执行 make qemu 时提示 "qemu-system-riscv64: command not found"
   原因：没有安装 RISC-V 版本的 QEMU 模拟器
   解决：执行 sudo apt install -y qemu-system-riscv

2. 问题：编译时出现无限递归警告导致编译失败
   原因：-Werror 选项将所有警告当作错误
   解决：修改 Makefile，移除 -Werror 选项

3. 问题：xv6-labs-2020 版本编译失败（kalloctest.c 参数错误）
   原因：实验版本有额外的测试代码
   解决：改用纯净版 xv6-riscv


四、实践心得

通过本次读书实践周，我完成了 xv6 操作系统的三个基础观察任务，对操作系统的核心运行机制有了直观的理解。

在系统调用方面，我追踪了 write 系统调用的完整路径。从用户程序调用 write() 开始，经过 usys.S 的汇编桩陷入内核，在 syscall.c 中根据系统调用号（a7寄存器）分发到具体的 sys_write() 函数。观察到执行 echo hello 时每个字符都触发一次 write 系统调用，证明了字符设备的输出是逐个字符处理的。

在进程调度方面，通过 scheduler() 中的日志，我看到进程 pid=1（init进程）和 pid=2（shell进程）在交替执行，每次切换都会打印 switch to 和 switch out of 日志。这让我直观理解了时间片轮转调度算法的工作原理。

在内存管理方面，kalloc() 的日志显示系统启动时分配了大量连续物理页，地址每次减少 4096 字节（一页的大小）。这说明 xv6 使用空闲链表管理物理内存，分配时直接从链表头部取出。

这次实验让我从理论走向实践，真正"看到"了操作系统在做什么。虽然只是简单的 printf 日志，但让我对系统调用、进程调度、内存管理这三个核心模块有了深刻认识。
