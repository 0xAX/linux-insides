# Global Descriptor Table

This part is the beginning of our journey through the concepts that we frequently encounter while learning about the Linux kernel for the [x86_64](https://en.wikipedia.org/wiki/X86-64) architecture. We will start by looking at a mechanism that has been a part of this architecture for a long time - memory segmentation.

Before a processor can execute instructions or access data in memory, there must be a mechanism that defines how memory is organized and how it can be accessed. The x86 architecture provides two mechanisms for memory management:

- [segmentation](https://en.wikipedia.org/wiki/Memory_segmentation)
- [paging](https://en.wikipedia.org/wiki/Memory_paging)

Paging is the primary memory management mechanism used by modern operating systems, but we will look at it in the next parts of this chapter. Today, we will focus on memory segmentation, which played an important role in earlier generations of x86 processors.

One of the fundamental data structures associated with memory segmentation is the **Global Descriptor Table**. Although most of the segmentation functionality is not used in 64-bit mode, the Global Descriptor Table has not disappeared from the architecture and still plays an important role in processor operations. Its descriptors no longer tell where memory segments are located, but, as we will see later, they still define whether code runs in 64-bit or compatibility mode and with which privilege level.

Our goal in this chapter is to understand what the Global Descriptor Table is, why it exists, how the processor uses it, and, of course, how all of this is implemented in the Linux kernel.

## Memory segmentation in protected mode

Before we start looking at memory segmentation, we need to know that x86 processors support several operating modes. As we saw in the chapter about the [boot process](../Booting/linux-bootstrap-1.md), the processor goes through three of them during boot:

- [Real mode](https://en.wikipedia.org/wiki/Real_mode)
- [Protected mode](https://en.wikipedia.org/wiki/Protected_mode)
- [Long mode](https://en.wikipedia.org/wiki/Long_mode)

Memory segmentation works differently depending on the operating mode of the processor. You can find information about how memory segmentation works in **real mode** in the chapter describing the [Linux kernel boot process](../Booting/linux-bootstrap-1.md). Here, we will start with protected mode, since this is where the Global Descriptor Table is first introduced.

Compared to real mode, memory segmentation in protected mode is completely redesigned. Fixed 64 KB real mode segments are gone. Instead, each segment is now defined by a special data structure called a `Segment Descriptor` which specifies the properties of a memory segment. The segment descriptors are stored in a special structure called the **Global Descriptor Table** or **GDT**. 

Whenever a segment register is loaded, the CPU consults the descriptor table to obtain information about the corresponding memory segment. But how does the CPU know where the Global Descriptor Table is located? The GDT is just a block of memory with its base address stored in a special CPU register called `gdtr`. In protected mode, this is a 48-bit register that consists of two parts:

- The size of the Global Descriptor Table in bytes minus one
- The address of the Global Descriptor Table

Later, we will see exactly how the Linux kernel builds and loads its GDT. For now, it's enough to know that the CPU provides a dedicated instruction to load the size and the address of the table into the `gdtr` register:

```assembly
lgdt gdt
```

So, the CPU always knows where to find the GDT, provided that its location has been loaded into the `gdtr` register.

## Segment descriptor structure

As mentioned above, the GDT contains **segment descriptors** which describe memory segments. Now let's see what these segment descriptors look like. In protected mode, each descriptor is 64 bits in size. The general layout of a segment descriptor is shown below:

![segment-descriptor](./images/segment-descriptor.svg)

Do not worry! I know it may look a little bit intimidating at first glance, especially in comparison to the relatively simple addressing in real mode, but we will go through it in detail. We will start from the bottom, from right to left.

The first field is `LIMIT 15:0`. It represents the first 16 bits of the segment limit. The second part is located at the bits `51:48`. As you may guess from the name of this field, it defines the upper boundary of a memory segment. With a 20-bit limit field, it may seem that the maximum size of a memory segment is limited to 1 MB, but this is not the case. The maximum size of a segment also depends on bit 55, called the granularity (`G`) bit:

- If `G=0`, the value of the `LIMIT` field is interpreted in bytes.
- If `G=1`, the value of the `LIMIT` field is interpreted in units of 4 KB.

When the granularity bit is set, the processor shifts the value of the `LIMIT` field to the left by `12` bits and sets the lower `12` bits to `1`. Based on this, the maximum possible value of the effective segment limit is `0xffffffff`, which allows us to have memory segments up to 4 GB in size.

The next field after the `LIMIT` field is `BASE`. We can see that it is split into three parts:

- the first part occupies bits from `16` to `31`
- the second part occupies bits from `32` to `39`
- the last third part occupies bits from `56` to `63` 

Together, these three parts form a 32-bit value. Again, as you may guess from the name of this field, its purpose is to store the base address of a memory segment.

The remaining fields in a segment descriptor represent flags that control different aspects of a segment, such as the type of memory. Let's take a look at the description of these flags:

| Flag    | Description                                                                                                                                         |
|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `Type`  | Describes the type of a memory segment.                                                                                                             |
| `S`     | Distinguishes system segments from code and data segments.                                                                                          |
| `DPL`   | Provides information about the privilege level of a segment. It can be a value from `0` to `3`, where `0` is the level with the highest privileges. |
| `P`     | Tells the CPU whether a segment is present in memory.                                                                                               |
| `AVL`   | Available for use by system software. It is ignored by the Linux kernel.                                                                            |
| `L`     | Indicates whether a code segment contains 64-bit code.                                                                                              |
| `D / B` | **Code segment:** sets the default size of instruction operands and addresses. `0` means 16-bit and `1` means 32-bit.                               |
| `D / B` | **Stack segment:** sets the stack pointer size. `0` means a 16-bit `sp` register and `1` means a 32-bit `esp` register.                             |
| `D / B` | **Expand-down data segment:** sets the highest valid offset in the segment. `0` means `0xFFFF` (64 KB) and `1` means `0xFFFFFFFF` (4 GB).           |

If the `S` flag of a segment descriptor is set, the descriptor describes either a code or a data segment. Otherwise, it is a system descriptor. Unlike code and data segments, which are used to store instructions and data, system segments contain special data structures used by the processor. The x86 architecture defines two such system segments:

- Task State Segment
- Local Descriptor Table

Besides system segment descriptors, system descriptors also include gate descriptors, but we will look at these in more detail later.

### Code and data segment types

When the `S` flag is set, the highest-order bit of the `TYPE` field determines whether the descriptor describes a data or a code segment:

- If this bit is clear, the descriptor describes a data segment.
- Otherwise, it describes a code segment.

The remaining three bits of the `TYPE` field depend on the type of a segment.

For a data segment, they are interpreted as follows:

- `Accessed` - indicates whether the segment has been accessed. The processor sets this bit when a segment selector referring to this segment is loaded into a segment register. This means that the processor does not only read the GDT, but may also write to it.
- `Write-Enable` - if set, the segment allows both read and write operations. Otherwise, it is read-only.
- `Expansion-Direction` - if clear, the segment expands upwards and the segment limit defines the upper boundary of valid offsets. If set, the segment expands downwards and the segment limit defines the lower, exclusive boundary of valid offsets. Such segments are useful for stacks. Since the stack grows downwards, the operating system can make it larger by lowering the limit, without moving the data that is already on the stack.

For a code segment, these three bits are interpreted as follows:

- `Accessed` - has the same meaning as for a data segment.
- `Read-Enable` - if set, the segment allows both execution and read operations. Otherwise, it is execute-only.
- `Conforming` - determines whether execution can be transferred to a code segment from a less privileged code segment without changing the current privilege level.

In the tables below you can find full information about possible states of the flags for code and data segments.

A data segment `Type` field:

| E (Expand-Down) | W (Writable) | A (Accessed) | Description                       |
| --------------- | ------------ | ------------ | --------------------------------- |
| 0               | 0            | 0            | Read-Only                         |
| 0               | 0            | 1            | Read-Only, accessed               |
| 0               | 1            | 0            | Read/Write                        |
| 0               | 1            | 1            | Read/Write, accessed              |
| 1               | 0            | 0            | Read-Only, expand-down            |
| 1               | 0            | 1            | Read-Only, expand-down, accessed  |
| 1               | 1            | 0            | Read/Write, expand-down           |
| 1               | 1            | 1            | Read/Write, expand-down, accessed |

A code segment `Type` field:

| C (Conforming) | R (Readable) | A (Accessed) | Description                        |
| -------------- | ------------ | ------------ | ---------------------------------- |
| 0              | 0            | 0            | Execute-Only                       |
| 0              | 0            | 1            | Execute-Only, accessed             |
| 0              | 1            | 0            | Execute/Read                       |
| 0              | 1            | 1            | Execute/Read, accessed             |
| 1              | 0            | 0            | Execute-Only, conforming           |
| 1              | 1            | 0            | Execute/Read, conforming           |
| 1              | 0            | 1            | Execute-Only, conforming, accessed |
| 1              | 1            | 1            | Execute/Read, conforming, accessed |

## Segment selector structure

So far, we have looked at how a segment descriptor defines the properties of a memory segment - its base, limit, type, and different flags. But how does the CPU actually refer to one of these descriptors during execution? Just like in real mode - using segment registers. The difference is in how the CPU interprets their value. In real mode, it multiplies the value by 16 to get the base address of a segment. In protected mode, the value is a segment selector that points to a segment descriptor. Each segment descriptor has an associated segment selector which is a 16-bit structure:

![segment-selector](./images/segment-selector.svg)

The meaning of the fields is:

| Field   | Description                                                                                                                   |
|---------|-------------------------------------------------------------------------------------------------------------------------------|
| `Index` | The entry number of the descriptor in the descriptor table.                                                                   |
| `TI`    | Indicates where to search for the descriptor. `0` means the Global Descriptor Table and `1` means the Local Descriptor Table. |
| `RPL`   | The privilege level requested by the selector.                                                                                |

When a program running in protected mode references memory, it specifies a segment and an offset within this segment. The CPU turns this pair into a single 32-bit address called a linear address. If paging is disabled, the linear address is used as the physical address. Otherwise, paging translates it into a physical address, as we will see in one of the next parts. The CPU takes the following steps to get a linear address:

1. A segment selector is loaded into one of the segment registers.
2. The CPU tries to find an associated segment descriptor in the Global Descriptor Table based on the `Index` value from the segment selector. If the descriptor was found, it is loaded into a special hidden part of this segment register.
3. The linear address will be the base address from the segment descriptor plus the offset from the instruction pointer or memory location referenced within an executed instruction.

## Global Descriptor Table in 64-bit mode

Now that we know how segmentation works in protected mode, let's see what changes when the processor switches to 64-bit mode.

Unlike in protected mode, most of the memory segmentation functionality is not used in 64-bit mode. The processor no longer performs segment limit checks. The base addresses of the segments associated with the `cs`, `ds`, `es` and `ss` segment registers are treated as zero, regardless of the values stored in the corresponding segment descriptors. There are two exceptions to this rule: the `fs` and `gs` segment registers. The base addresses associated with these registers can still have non-zero values and are taken into account during address calculation. As we will see later, the Linux kernel makes use of this functionality.

At this point, you may wonder why we still need the Global Descriptor Table if most of the memory segmentation functionality is disabled. The answer is that, besides defining the location and size of memory segments, segment descriptors contain other information that is still important in 64-bit mode.

The most important part of this information is in the code segment descriptor. The `L` flag tells the processor how to execute code from the segment. If the flag is set, the code is executed in 64-bit mode. Otherwise, the processor executes it in compatibility mode, which allows running 32-bit programs under a 64-bit kernel.

In compatibility mode, the `D` flag has the same meaning as in protected mode. In 64-bit mode, `D` must be clear, since the combination `L=1` and `D=1` is reserved. The `DPL` field also retains its meaning, as the processor checks privilege levels in the same way as in protected mode.

The `fs` and `gs` segments, which we mentioned above, are a special case. Loading a segment selector into one of these registers still takes the base address from the segment descriptor, but only 32 bits of it, since this is the size of the `BASE` field. To set a full 64-bit base address, the kernel writes it to the `IA32_FS_BASE` or `IA32_GS_BASE` [model-specific registers](https://en.wikipedia.org/wiki/Model-specific_register), which are mapped to the hidden base part of the `fs` and `gs` registers.

Another important change concerns the system descriptors that we have seen above. A Task State Segment or a Local Descriptor Table can be located anywhere in the 64-bit address space, so a 32-bit `BASE` field is not enough to describe it. That is why in 64-bit mode these descriptors are expanded to 16 bytes and occupy two entries in the Global Descriptor Table. The first 8 bytes have almost the same format as a usual segment descriptor, and the next 8 bytes contain the upper 32 bits of the base address followed by reserved bits:

![system-segment-descriptor](./images/system-segment-descriptor.svg)

The last change concerns the `gdtr` register itself. In 64-bit mode, the address of the Global Descriptor Table is 64 bits wide, so the register is expanded from 48 to 80 bits: 16 bits for the size of the table and 64 bits for its address.

Compared to protected mode, the GDT in 64-bit mode is small and simple. As we mentioned at the beginning, most of its descriptors no longer describe where a segment is located in memory. Instead, they define in which mode the code should run and with which privilege level.

## Global Descriptor Table in the Linux kernel

After we saw the structure of the Global Descriptor Table and how it is used by the processor in different operating modes, I think it is finally time to see how the kernel builds and manages the GDT.

The Linux kernel builds and loads a GDT for the first time right before switching to protected mode. Yes, I said "for the first time" because the kernel can load or reload the GDT multiple times. For example, it loads its own GDT when the bootloader passes control to the kernel directly in protected or long mode. If you have read the chapter about the Linux kernel boot process, you should already know this. If not, I highly recommend doing so. You can find more information in the [Kernel booting process - Part 3](../Booting/linux-bootstrap-3.md) and the following parts of that chapter. Here, we will only take a closer look at the structures that the kernel uses to load and manage the GDT.

The core structure here is the `desc_struct`, defined in the [arch/x86/include/asm/desc_defs.h](https://github.com/torvalds/linux/blob/master/arch/x86/include/asm/desc_defs.h) header file. This structure represents an 8-byte segment descriptor and, as you may have already guessed, its fields correspond to the fields of the segment descriptor that we looked at earlier. This structure looks like this:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/include/asm/desc_defs.h#L66-L71 -->
```C
struct desc_struct {
	u16	limit0;
	u16	base0;
	u16	base1: 8, type: 4, s: 1, dpl: 2, p: 1;
	u16	limit1: 4, avl: 1, l: 1, d: 1, g: 1, base2: 8;
} __attribute__((packed));
```

The base and the limit are split into several fields, just like in the segment descriptor. The rest of the fields have the same names as the flags we looked at above. The Global Descriptor Table is just an array of such structures:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/include/asm/desc.h#L44-L48 -->
```C
struct gdt_page {
	struct desc_struct gdt[GDT_ENTRIES];
} __attribute__((aligned(PAGE_SIZE)));

DECLARE_PER_CPU_PAGE_ALIGNED(struct gdt_page, gdt_page);
```

The GDT has `16` entries on x86_64 specified by the `GDT_ENTRIES` macro. The second important point is that the `gdt_page` variable is not a single global table but a per-CPU variable, so every processor in the system gets its own copy of the GDT. This is needed because some entries, like the Task State Segment descriptor, are different for each CPU.

How does a processor know where its own copy is located? As we already know, the CPU finds the GDT through the `gdtr` register. The value that the kernel loads into it with the `lgdt` instruction is represented by the `desc_ptr` structure:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/include/asm/desc_defs.h#L164-L167 -->
```C
struct desc_ptr {
	unsigned short size;
	unsigned long address;
} __attribute__((packed)) ;
```

The two fields of this structure correspond to the two parts of the `gdtr` register:

- the size of the table minus one
- the address of the table

The [`packed`](https://www.gnu.org/software/c-intro-and-ref/manual/html_node/Packed-Structures.html) attribute tells the compiler not to add any padding between the fields. Without it, the address would be aligned to 8 bytes and the structure would no longer match the 80-bit `gdtr` register that the `lgdt` instruction loads. Let's take a look at how the kernel fills this structure and loads the GDT of a given processor:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/kernel/cpu/common.c#L760-L767 -->
```C
void load_direct_gdt(int cpu)
{
	struct desc_ptr gdt_descr;

	gdt_descr.address = (long)get_cpu_gdt_rw(cpu);
	gdt_descr.size = GDT_SIZE - 1;
	load_gdt(&gdt_descr);
}
```

The implementation of this function is pretty simple. It gets the address of the given processor's copy of the GDT using the `get_cpu_gdt_rw()` function, calculates the size of the table minus one, and puts both values into the `desc_ptr` structure. The last step is to call `load_gdt()`, which executes the `lgdt` instruction to load the size and the address of the table into the `gdtr` register.

The kernel knows how to load the GDT, but before it loads anything, the GDT must be filled with descriptors. To initialize the code and data descriptors, the kernel uses the `GDT_ENTRY_INIT` macro:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/include/asm/desc_defs.h#L73-L88 -->
```C
#define GDT_ENTRY_INIT(flags, base, limit)			\
	{							\
		.limit0		= ((limit) >>  0) & 0xFFFF,	\
		.limit1		= ((limit) >> 16) & 0x000F,	\
		.base0		= ((base)  >>  0) & 0xFFFF,	\
		.base1		= ((base)  >> 16) & 0x00FF,	\
		.base2		= ((base)  >> 24) & 0x00FF,	\
		.type		= ((flags) >>  0) & 0x000F,	\
		.s		= ((flags) >>  4) & 0x0001,	\
		.dpl		= ((flags) >>  5) & 0x0003,	\
		.p		= ((flags) >>  7) & 0x0001,	\
		.avl		= ((flags) >> 12) & 0x0001,	\
		.l		= ((flags) >> 13) & 0x0001,	\
		.d		= ((flags) >> 14) & 0x0001,	\
		.g		= ((flags) >> 15) & 0x0001,	\
	}
```

The macro takes the flags, the base address and the limit of a segment and spreads them over the fields of the `desc_struct` structure. Each field gets its part of a value with a simple shift and mask. For example, the lower 16 bits of the base go to `base0`, the next 8 bits go to `base1`, and the last 8 bits go to `base2`.

The flags for the code and data descriptors are built from the following macros, defined in the same header file:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/include/asm/desc_defs.h#L40-L43 -->
```C
#define _DESC_DATA		(_DESC_S | _DESC_PRESENT | _DESC_ACCESSED | \
				 _DESC_DATA_WRITABLE)
#define _DESC_CODE		(_DESC_S | _DESC_PRESENT | _DESC_ACCESSED | \
				 _DESC_CODE_READABLE | _DESC_CODE_EXECUTABLE)
```

If we compare these flags with the tables above, we can see that out of all possible types, the kernel uses only two:

- `Execute/Read, accessed` for code segments
- `Read/Write, accessed` for data segments

The kernel also sets the `Accessed` bit itself, so the processor does not have to write it to the GDT.

With all of this, every processor gets its own GDT, filled with descriptors and loaded into its `gdtr` register. To use a descriptor from this table, the kernel needs a segment selector that points to it. The selectors for the kernel and user space segments are defined in the [arch/x86/include/asm/segment.h](https://github.com/torvalds/linux/blob/master/arch/x86/include/asm/segment.h) header file:

<!-- https://raw.githubusercontent.com/torvalds/linux/refs/heads/master/arch/x86/include/asm/segment.h#L206-L218 -->
```C
/*
 * Segment selector values corresponding to the above entries:
 *
 * Note, selectors also need to have a correct RPL,
 * expressed with the +3 value for user-space selectors:
 */
#define __KERNEL32_CS			(GDT_ENTRY_KERNEL32_CS*8)
#define __KERNEL_CS			(GDT_ENTRY_KERNEL_CS*8)
#define __KERNEL_DS			(GDT_ENTRY_KERNEL_DS*8)
#define __USER32_CS			(GDT_ENTRY_DEFAULT_USER32_CS*8 + 3)
#define __USER_DS			(GDT_ENTRY_DEFAULT_USER_DS*8 + 3)
#define __USER_CS			(GDT_ENTRY_DEFAULT_USER_CS*8 + 3)
#define __CPUNODE_SEG			(GDT_ENTRY_CPUNODE*8 + 3)
```

The value of each selector is built from the index of its entry in the GDT. Multiplying the index by `8` shifts it three bits to the left, past the `TI` and `RPL` fields that we saw in the segment selector figure. This leaves `TI` clear, so the selector refers to the GDT. For the user space selectors, the kernel also adds `3`, which sets `RPL` to the lowest privilege level. For example, the kernel code segment selector `__KERNEL_CS` is `0x10`, while the user space code segment selector `__USER_CS` is `0x33`.

These are the most crucial structures and macros that the kernel needs to build and load the GDT. There are a few more details in the implementation, but with what we have learned so far, the rest of the code should be much easier to understand.

Of course, we have not covered every detail of segmentation in the x86 architecture. If you are curious to learn more, I would recommend reading sections 3.4 and 3.5 of the [Intel Software Developer's Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html), Volume 3A.

## Conclusion

This is the end of the first part about x86_64 fundamentals. If you have questions or suggestions, feel free to ping me on X - [0xAX](https://twitter.com/0xAX), drop me an [email](mailto:anotherworldofworld@gmail.com), or just create an [issue](https://github.com/0xAX/linux-insides/issues/new).

In the next part, we will look at the Interrupt Descriptor Table.

## Links

Here is the list of the links that you may find useful during reading of this part:

- [x86_64](https://en.wikipedia.org/wiki/X86-64)
- [Memory segmentation](https://en.wikipedia.org/wiki/Memory_segmentation)
- [Paging](https://en.wikipedia.org/wiki/Memory_paging)
- [Real mode](https://en.wikipedia.org/wiki/Real_mode)
- [Protected mode](https://en.wikipedia.org/wiki/Protected_mode)
- [Long mode](https://en.wikipedia.org/wiki/Long_mode)
- [Model-specific register](https://en.wikipedia.org/wiki/Model-specific_register)
- [GCC packed structures](https://www.gnu.org/software/c-intro-and-ref/manual/html_node/Packed-Structures.html)
- [Linux kernel boot process](../Booting/linux-bootstrap-1.md)
- [Kernel booting process - Part 3](../Booting/linux-bootstrap-3.md)
