# System setup
## Sapphire Rapids silicon
User Interrupts is supported by all pre-production steppings of SPR. Being a core cpu feature, no special BIOS settings are needed to enable it. The feature is enabled by default.

# Kernel
## Base enabling
Linux kernel support for User Interrupts has not been merged upstream in Linus' tree. However, the proof-of-concept patches are available publicly in a git repo at: https://github.com/intel/uintr-linux-kernel.  
It includes the base feature enabling along with manpages and additional tests. Use the uintr-next branch for the latest stable code.
 
The above patches are based on the community feedback on the prior RFC patches:
https://lore.kernel.org/lkml/20210913200132.3396598-1-sohil.mehta@intel.com/.
 
Use CONFIG_X86_USER_INTERRUPTS=y to compile the kernel with base User Interrupts support.
Set CONFIG_X86_UINTR_BLOCKING=n unless you really need blocking support as described below.
 
The entire feature can be disabled at boot time using the 'nouintr' kernel parameter.

## Interrupting blocking system calls
User interrupts are delivered to applications immediately if they are running in userspace (ring-3). However, if a receiver task has blocked in the kernel and scheduled out then the interrupt will only get delivered when the application gets scheduled again.
 
Enabling support for blocking would allow system calls like read(), sleep() etc; to be interrupted when a user interrupt is initiated. This behavior is similar to the mechanism provided by signals.
 
Set CONFIG_X86_UINTR_BLOCKING=y and use the special interrupt handler flags described in the manpages.
 
The current support for interrupting blocking system calls is experimental and flaky. Enable this only if you specifically need this feature. Failures/hangs can happen when the blocking support is stressed.

## Kernel page table isolation (KPTI) support
KPTI is a security measure to isolate kernel and user memory mappings to mitigate side channels attacks such as Meltdown. 
 
SENDUIPI is a special ring-3 instruction that makes a supervisor mode memory access to the UPID and UITT memory. Without special support KPTI needs to be disabled for User IPIs to work. Processors that support user interrupts (SPR) are not affected by Meltdown so the auto mode of KPTI will default to off.
 
Users who want to force enable KPTI on SPR would need additional patches to use user interrupts:  
[Link to the branch: TBD]

## Notes
* A custom toolchain is -not- needed to build the uintr kernel patches.
* The kernel enabling is still in the initial phases. Therefore, a lot of the APIs are expected to change as the patches mature.

# Userspace
## GCC and binutils:
To make it easier to for applications to use User Interrupts the toolchain needs to be updated.

GCC 11.1 and Binutils 2.36.1 has support for this. Please install these or any newer versions available.
 
If you want to build these tools, use the released branch from the following repos:  
binutils: https://sourceware.org/git/binutils-gdb.git  
gcc: https://gcc.gnu.org/git/gcc.git

## Manpages
The manpages that describe the system call APIs are available at:  
https://github.com/intel/uintr-linux-kernel/tree/uintr-next/tools/uintr/manpages/.

## Sample
A sample application showcasing User IPI is available at:  
https://github.com/intel/uintr-linux-kernel/blob/uintr-next/tools/uintr/manpages/0_overview.txt

## Kernel selftests
Base selftest: https://github.com/intel/uintr-linux-kernel/tree/uintr-next/tools/testing/selftests/x86/uintr.c  
Extensive test suite: https://github.com/intel/uintr-linux-kernel/tree/uintr-next/tools/testing/selftests/uintr  

# Library support

libuintr: [Link TBD]  
This is a very thin library (early prototype) for applications to use. It helps by:
1. Providing a vector-to-callback redirection.
2. Abstracting the system calls into friendlier functions.
3. Abstracting the compiler intrinsics.
 
Readme and sample included in the sources.

liburing: https://github.com/intel/uintr-liburing  
liburing is the application library for io_uring. Our fork of this application library has support user interrupts.


# Micro-benchmarks
## Inter-process communication
IPC bench: A benchmark comparing User IPIs with existing mechanisms like Signals, eventfd, etc. is available at:  
https://github.com/intel/uintr-ipc-bench/

## Io_uring event completion notifications
Compare completion latencies of different kernel-to-user notification mechanisms such as eventfd and uintr in polling and blocking modes.  
[Link TBD]

# Help
If you need any help, please reach out to the following people:
 
* Sohil Mehta <sohil.mehta@intel.com>
* Ramesh Thomas <ramesh.thomas@intel.com>