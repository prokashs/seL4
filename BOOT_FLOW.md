# seL4 Boot Flow: From Power-On to Hello World

## 1. Hardware & Firmware (BIOS/UEFI)
1. **Power On**: The x86 CPU starts in Real Mode.
2. **BIOS/UEFI**: Initializes basic hardware (RAM, PCI).
3. **Bootloader (GRUB)**: Loaded from the ISO/Disk. It switches the CPU to Protected Mode (32-bit) and supports Multiboot.

## 2. Kernel Entry (The Microkernel)
1. **Kernel Loading**: GRUB loads `kernel-x86_64-pc99` (the seL4 kernel) and `hello-world-image` (your app) into memory.
2. **Kernel Initialization (`src/kernel/main.c`)**:
   - Sets up the Global Descriptor Table (GDT) and Interrupt Descriptor Table (IDT).
   - Enables Paging and switches to Long Mode (64-bit).
   - Scans hardware (ACPI, IOAPIC) and available RAM.
   - **Bootstrap Thread**: The kernel creates the initial capabilities (caps) for all hardware resources.

## 3. Creating the Root Task (User Space)
1. **User Image Loading**: The kernel locates your `hello-world-image` in memory (passed as a module by GRUB).
2. **Root Thread Setup**: The kernel creates the first TCB (Thread Control Block) for your application.
3. **Capability Distribution**: The kernel gives the Root Task **ALL** remaining system resources:
   - **Root CNode**: Containing caps for IRQs, IO Ports, and all free RAM (Untyped Memory).
   - **BootInfo Frame**: A special page mapped into your address space containing the list of all these caps.

## 4. Root Task Execution (Your Code)
1. **Entry Point (`_start`)**: The execution jumps to the entry point defined in `crt0.S` (C Runtime).
2. **Runtime Initialization**:
   - Sets up the stack and heap.
   - Initializes TLS (Thread Local Storage).
   - Calls `main(argc, argv)`.

## 5. Inside Your Shell (`main.c`)
1. **`init_port_cap()`**:
   - **Retrieve BootInfo**: We call `platsupport_get_bootinfo()` to find where the kernel put our resource list.
   - **Initialize Simple**: We use `simple_default_init_bootinfo` to parse this list.
   - **Cap Minting**: We ask the kernel (via syscall) to create a copy of the IO Port capability for COM1 (0x3F8) into our CNode at slot 100.
2. **`main()` Loop**:
   - **Polling**: We execute `seL4_X86_IOPort_In8` on the status register (0x3FD) to check for data.
   - **Reading**: If data is ready, we read the character from the data register (0x3F8).
   - **Echo**: We print the character back using `printf` (which uses `seL4_DebugPutChar` syscall).