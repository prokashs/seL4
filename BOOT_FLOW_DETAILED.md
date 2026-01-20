# seL4 Deep Dive: Source-Level Boot Flow (x86_64)

## 1. Kernel Entry (Assembly to C)
1. **Entry Point (`src/arch/x86/64/head.S`)**:
   - This is the first code executed after the bootloader (GRUB) jumps to the kernel.
   - It initializes the 64-bit page tables and switches the CPU into **Long Mode**.
   - It sets up a temporary stack.
   - Finally, it calls the C entry point: `call init_kernel`.

2. **Kernel Initialization (`src/kernel/main.c`)**:
   - Function `init_kernel()` is reached.
   - It initializes hardware subsystems (Interrupts, Timers, GDT).
   - It parses the Multiboot information provided by GRUB.
   - It creates the **Initial Thread** (your Root Task).

3. **Starting Userland (`src/kernel/main.c`)**:
   - Function `init_initial_thread()` is called.
   - The kernel prepares the Root Task's CSpace and VSpace.
   - It loads the userland binary (your app) into memory.
   - It sets the instruction pointer (`rip`) of the root task to its entry point.
   - Finally, it calls `restore_user_context()` to switch the CPU to Ring 3 (User Mode).

## 2. Userland Entry (Assembly to C)
1. **Userland Entry (`projects/sel4runtime/crt/sel4_arch/x86_64/crt0.S`)**:
   - The first code your application runs.
   - It clears registers and sets up the user-level stack.
   - It captures the **BootInfo** pointer passed by the kernel in a register (usually `rdi`).
   - It calls the runtime initialization: `call _sel4runtime_init`.

2. **Runtime Setup (`projects/sel4runtime/src/init.c`)**:
   - Function `_sel4runtime_init()` handles environment setup (TLS, Heap).
   - It ensures the `__sel4_bootinfo` global variable is set.
   - Finally, it calls your `main(argc, argv)`.

3. **Your Shell Application (`hello-worldxtknk9zo/src/main.c`)**:
   - Your code takes over.
   - You initialize the serial port capability and enter your command loop.