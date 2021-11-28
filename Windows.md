
# SSDT (System Service Descriptor Table)
-----
### NTAPI (Native API)
- exposes thousands of kernel and executive functions.
- the OS also provides access to a lot of these functions to user mode applications, mainly through **ntdll.dll** and some other libraries.
-----
- The SSDT is used to resolve the address of the corresponding function within **ntoskrnl.exe**.
- In modern Windows kernels, two SSDTs are used (a parameter passed by the calling userspace application determines which SSDT shall be used):
  - _generic routines_ (**KeServiceDescriptorTable**);
  - (**KeServiceDescriptorTableShadow**) for _graphical routines_.
- SSDT hooks work by simply replacing the pointer of a system function with a pointer to a custom function in the SSDT. This works great unless **PG (PatchGuard)** is active. If **PG** detects any modification of the SSDT (and most of the ntroskrnl image) it will cause the system to crash through bugcheck CRITICAL_STRUCTURE_CORRUPTION.
- most of the system call functions are implemented in **ntoskrnl.exe**, but a chunk of them is also located inside the **win32k family of drivers**, which are primarily used for graphics and mouse/keyboard support.
- The kernel, **ntoskrnl.exe**, is almost fully protected by PG (with some exceptions) and the win32k driver subsystem is also supposed to be, judging by the value 0x102 as the parameter 4 of the **CRITICAL_STRUCTURE_CORRUPTION** bugcheck.


# LINKS
1. https://lesnik.cc/mysyscall-hijacking-windows-system-calls-for-personal-use/
2. https://resources.infosecinstitute.com/topic/hooking-system-service-dispatch-table-ssdt/