The x86 CPU has evolved over time, adding features to support larger and larger memory spaces with more and sophisticated access controls. This has left a somewhat confusing heap of registers, tables & techniques that work together to make memory work on a modern system. The OSDev Wiki does a decent job of explaining what a lot of these **are** and what they **do** but doesn't necessarily explain how to use them, or indeed if you even need them. So lets try and do that.

# Evolution of the x86

In order to understand why things are the way they are today it might make sense to step through the various iterations of memory management in the x86 line of processors.

## 8086

The 8086 is a 16 bit CPU. It treats data as 16 bit wide words, and has a series of 16 bit registers. Crucially its Instruction Pointer (IP) register is 16 bits. That means that an executable instruction can be fetched from a memory address between 0x0000 (0) and 0xFFFF (65535) - in other words, it can fetch an instruction from only 64k of memory.

Except the 8086 can actually **access** 1MB of memory, with 20 address lines. That means it can address memory from 0x00000 to 0xFFFFF (1048575). To do that it needs an extra 4 bits to form the address. Those 4 bits come from one of the **segment registers**.

The 8086 has 4 special purpose registers: CS, DS, ES & SS. These are the segment registers. When it accesses memory, the 8086 combines the address in the instruction (or instruction fetch) with the value held in one of the segment registers, and calculates the *actual* memory address that it uses on the memory bus. Sometimes the segment register it uses is implicit, sometimes the segment register to be used can be explicitly specified with the instruction. Each of the four segment registers therefore has a designated purpose:

* CS - The "code" segment. This is used implicitly when the CPU fetches the next instruction.
* DS - The "data" segment. This is used implicitly with most CPU instructions which fetch data.
* SS - The "stack" segment. This is used implicitly for stack instructions (E.g. `push`, `pop`)
* ES - The "extra" segment. This can be used explicitly instead of E.g. DS, and is always used for certain string instructions (E.g. `movs`)

The DS, SS & ES segment registers can be set explicitly E.g. `mov ds, ax` but CS is special and can only be changed by certain instructions - the reason being if you change CS the very next instruction the CPU fetches will come from an entirely different chunk of memory. The OSDev Wiki provides a [more detailed overview](https://wiki.osdev.org/Segmentation#Operations_that_affect_segment_registers).

So how do you get from a 16 bit address to a 20 bit address? Each segment register can be set with a "base" address. This 16 bit address is then shifted left by 4 bits to generate the "segment", and the address (from the instruction or instruction fetch) is added to the segment as an "offset" - the result is the physical address.

An example is probably useful. We'll start with a segment of 0x6887 (`0110 1000 1000 0111`) and an offset of 0xB4A9 (`1011 0100 1010 1001`)

|Binary|Hex (Decimal)| |
|---|---|---|
|`1011 0100 1010 1001`|`0xB4A9` (46249)|16 bit offset value|
|`0110 1000 1000 0111`|`0x6887` (26759)|16 bit value in a segment register|
|`0110 1000 1000 0111 0000`|`0x68870` (428144)|16 bit value shifted left by 4 bits to give a 20 bit value. Lower 4 bits are empty|
|`0111 0011 1101 0001 1001`|`0x73D19` (474393)|Shifted 20 bit segment value + the 16 bit value. The final 20 bit address|

## 80286

The Intel 80286 increased the addressable memory space to 24 bits (16MB), added virtual memory support and new memory management features with its protected mode. The existing segment registers are re-purposed, and the implementation is flawed but forms the basis of the later 80386 implementation. This is where our confusion begins.

The 286 replaces the straight "segment register value + offset" math with a series of "descriptor tables" - these are the Global Descriptor Table (GDT) and one or more of a Local Descriptor Table (LDT). There is also a special descriptor called the Task State Segment (TSS), which is not a table. It also added some other tables & descriptors (the Interrupt Descriptor Table, Call Gates, Task Gates etc.) that are out of scope here, so we'll skip those for now.

The descriptor tables can hold a series of "segment descriptors". Each descriptor describes a segment - its base (24 bits), its size (actually a "limit", 16 bits), its "privilege level" (between 0 to 3, which is where we get the current privilege rings) and some flags. The segment register then holds an offset into the table, making it a segment **selector**. A physical address is calculated by the CPU looking up the segment descriptor from the appropriate table & segment register, where it gets the base address and adds that. The final address must fall within the size of the segment (its base + its limit) - this has the immediate and fatal flaw that each segment can only be a maximum of 64kb in size.

Wikipedia provides a fairly good overview of how the [80286 segments](https://en.wikipedia.org/wiki/X86_memory_segmentation#80286_protected_mode) work, but in practice the exact implementation was a technological dead end that almost nobody used.

## 80386

The 80386 was Intel's first 32 bit CPU. It extended the address space to a full 32 bits, and recognised the mistakes made with the 80286's memory management implementation. Instead of replacing the 286's implementation it instead extends it. This is where our confusion grows.

The 386 keeps the descriptor table approach of the 286, with the GDT, LDT(s), IDT & TSS and the segment registers as segment selectors. It also adds two additional segment registers, FS & GS, as "general purpose" segment selectors. This brings the full set of segment registers to:

* CS - Code segment selector
* DS - Data segment selector
* ES - Extra segment selector
* FS - General purpose segment selector
* GS - General purpose segment selector
* SS - Stack segment selector

One significant change is that the segment base is now 32 bits and the limit is 20 bits. The descriptor can specify the "granularity" of the limit as either bytes or "pages", where each page is 4kb. This means in practice that a single segment can cover the entire 4GB of address space - simply shift the 20 bit limit left by 12 bits:

|Binary|Hex (Decimal)| |
|---|---|---|
|`1111 1111 1111 1111 1111`|`0xFFFFF` (1048575)|The maximum limit for a descriptor - 1MB|
|`1111 1111 1111 1111 1111 0000 0000 0000`|`0xFFFFF000` (4294963200)|The limit, shifted left by 12 bits|

The lower 12 bits are then an offset within the 4kb page (0x000 - 0xFFF)

## Descriptor tables

The following applies to the 386 implementation.

### Global Descriptor Table

The [Global Descriptor Table](https://wiki.osdev.org/Global_Descriptor_Table) (GDT) is a list of **segment descriptors**. Each descriptor is 8 bytes in length:

|Address| |
|---|---|
|Offset + 0|Descriptor 0|
|Offset + 8|Descriptor 1|
|Offset + 16|Descriptor 2|
|...|...|

This list of addresses is loaded into a special internal Global Descriptor Table Register (GDTR) using the `lgdt` instruction. The instruction takes the address of a _second_ 6 byte *GDT Descriptor* that tells the CPU where to find the GDT and how large it is:

```
struct gdt_descriptor {
  uint16_t limit;   // The size of the GDT, minus one byte
  uint32_t offset;  // Address of the GDT
} __attribute__((packed));
```

Because Intel wished to keep backwards compatibility with the 286, the segment descriptors themselves are a mess with parts of the base & limit scattered across multiple locations:

<img width="492" height="247" alt="Screenshot 2026-12-23 at 15 01 47" src="https://github.com/user-attachments/assets/54efb010-d1b2-4d83-9d0f-c2787fdf345a" />

The simplest way to represent this is with a bit-field struct:

```c
struct segment_descriptor {
  uint16_t limit_low;
  uint16_t base_low;
  uint8_t  base_mid;
  uint8_t  type : 4;
  uint8_t  s    : 1;
  uint8_t  dpl  : 2;
  uint8_t  p    : 1;
  uint8_t  limit_high : 4;
  uint8_t  avail: 1;
  uint8_t  l    : 1;
  uint8_t  d    : 1;
  uint8_t  g    : 1;
  uint8_t  base_high;
};
```
The access byte & flags are [described in detail](https://wiki.osdev.org/Global_Descriptor_Table#Segment_Descriptor) on the OSDev Wiki, but the S flag tells the CPU what the segment descriptor is describing: if it is not set (`0`) then the descriptor is describing a "system segment". A system segment is either a Local Descriptor Table (LDT) or a Task State Segment (TSS) or a gate (we'll skip these, for now).

### Local Descriptor Table

The [Local Descriptor Table](https://wiki.osdev.org/Local_Descriptor_Table) (LDT) is similar to the GDT, as a list of segment descriptors. Each process can, in theory, have its own LDT that in turn defines its own segment descriptors which define the memory that the process can access. An LDT can only hold code & data segment descriptors (or Call & Task Gates). Other than that an LDT is defined in the same way as the GDT and contains the same segment descriptors as the GDT, and the `lldt` instruction takes a segment selector that describes the LDT in the GDT.

### Task State Segment

The [Task State Segment](https://wiki.osdev.org/Task_State_Segment) (TSS) is not really a segment descriptor - it is a structure in memory that contains task state. The TSS is intended to be used with Hardware Task Switching - each task (process, thread) has its own descriptor in the GDT, which describes its own TSS. During a task switch the CPU writes the state of the current task into its TSS, and then loads the next tasks state from the next TSS.

The TSS contains a reference to an LDT (the LDTR selector field) which means that each task can be given its own segments, which automatically change during a task switch.

### Segment selectors

A segment selector is a 16 bit value that provides the index into the descriptor table, a flag to tell the CPU which table to use (the GDT or the current LDT), and the requested privilege level (RPL):

|15-3|2|1-0|
|---|---|---|
|Index|Table|RPL|

The index is a 13 bit value (a GDT or LDT can only contain a maximum of 8192 entries). The "table" flag is `0` when the index is for the GDT, and `1` if the index is for the LDT. The RPL is 2 bits and is one of the privilege levels (0 - 3).

#### Privilege levels

The x86 defines four privilege levels. Level 0 is the "most" privileged and 3 is the "least" privileged (yes, a higher number means less). These are defined by Intel as "privilege rings" - imagine a series of rings with 0 in the centre, surrounded by 1, then 2, then 3. Code running at lower privilege levels can not access a segment with a higher privilege - user space code running in ring 3 can not access a segment that belongs to ring 0.

Each segment descriptor defines the Descriptor Privilege Level (DPL), and the segment selector defines the Requested Privilege Level (RPL) that it wishes to access. This includes the privilege level bits of the Code Segment selector in the CS register. When a data segment selector is loaded, the CPU checks that the RPL and the current CPL (whichever is greater) is at or above the segment's DPL (numerically, less than or equal). In other words:

`max(CPL, RPL) <= DPL`

As an example, imagine that someone was trying to load the FS register with a selector that had an RPL of 0, pointing to a descriptor in the GDT that has a DPL of 0 (a kernel segment). Their code is running in ring 3, so the CS segment selector already has an RPL of 3. So:

`max(3, 0) <= 0`

will fail.

The stack segment selector (SS) is even more strict, and the CPL, RPL & DPL must all *match* when the stack segment selector is loaded:

`CPL == RPL == DPL`

Because the CPL is checked, and CS can only be changed by a control transfer that the CPU checks against the same rules (or by a gate that lands in kernel code), a user can't simply set one of the segment registers to a kernel segment & RPL and access memory with a higher privilege level.

# What you actually need

The x86 architecture started with pure memory segmentation, takes a swerve through the 286 and onto the 32 bit foundation of the 386 with some modification. It adds a lot of stuff that the designers thought were a good idea, but in practice it turns out we don't need - like hardware multitasking. Some things are baked into the design, though - so we must have a GDT, and that GDT must contain some segment descriptors.

The first entry in the GDT **must** be an empty (NULL) descriptor - this is used to trap code that is running without a valid segment descriptor.

In practice most operating systems configure "flat" segments - that is, every segment spans the entire 4GB of the available memory space, with the base set to 0x00 and the limit set to 0xFFFFF. The 386 provides 4 levels of protection (ring 0 to 3), and again in practice most operating systems only use two of these: ring 0 (most privileged) for the kernel and ring 3 (least privileged) for user-space. With one code segment and one data segment per privilege level, that means you only need 5 segment descriptors:

|Base|Limit|Privilege|Segment| |
|---|---|---|---|---|
|0x0|0x0|0|None|Null segment|
|0x0|0xFFFFF|0|Code|Kernel code segment|
|0x0|0xFFFFF|0|Data|Kernel data segment|
|0x0|0xFFFFF|3|Code|User code segment|
|0x0|0xFFFFF|3|Data|User data segment|

> [!NOTE]
> This doesn't mean that user-space programs can access kernel memory - virtual memory (paging) address translation applies. The segment descriptors just mean that the kernel & user space both have access to the full 4GB of (virtual) address space.

Most operating systems do not use hardware task switching, but due to the way that the 386 handles interrupts then if we want our kernel to run any user-space code then we still need at least one TSS. This TSS only needs to set a handful of the fields in the full TSS - `ss0` must contain a valid GDT selector and `esp0` must contain the location of the stack. Most operating systems only use this for interrupts, and so these are normally the kernel selector & stack address.

An OS that only uses software task switching doesn't need anything else - no LDTs, no additional TSSs, no additional segments.

> [!TIP]
> If your system never runs any code outside of ring 0 (I.e. it doesn't have "user space") you don't even need the TSS - when an interrupt happens the segment selector & stack pointers will already be valid so there's nothing for the CPU to switch.

> [!NOTE]
> If you want to use Task Gates to [catch double faults](https://wiki.osdev.org/Triple_Fault) then you'll probably want a second TSS - this TSS will need to be configured more completely.

## Example

A basic setup looks a little like this, but I'll skip a lot of the setup:

```c
enum
{
  SEG_PRESENT   = 0x80,
  SEG_DPL0      = 0x00,
  SEG_DPL3      = 0x60,
  SEG_CODE_DATA = 0x10,                   /* S bit: not a system descriptor */
  SEG_EXEC      = 0x08,
  SEG_RW        = 0x02,
  SEG_ACCESSED  = 0x01,
  SEG_SYS_LDT   = 0x02,                   /* system type: an LDT */
  SEG_SYS_TSS32 = 0x09,                   /* system type: a 32-bit TSS, available */
};

enum
{
  FLAG_GRAN_4K = 0x8,                     /* limit counts pages */
  FLAG_32BIT   = 0x4,                     /* D/B: 32-bit operands and stack */
  FLAGS_SYSTEM = 0x0                      /* byte granular, as LDT and TSS limits are */
};

enum
{
  GDT_NULL,
  GDT_KERNEL_CODE,
  GDT_KERNEL_DATA,
  GDT_USER_CODE,
  GDT_USER_DATA,
  GDT_TSS,
  GDT_ENTRIES
};

enum {
  DTR_SIZE = 6
};

typedef uint64_t descriptor;

object desc_table
{
  descriptor *table;
  int count;
  uint8_t reg[DTR_SIZE];                  /* limit:16 base:32, the lgdt operand */

  methods
  {
    void Set(int index, uint32_t base, uint32_t limit, uint8_t access, uint8_t flags);
    uint16_t Selector(int index, int rpl) const;
  };
};

void desc_table::Set(int index, uint32_t base, uint32_t limit, uint8_t access, uint8_t flags)
{
  descriptor d = 0;

  /* The low dword: limit 15..0, then base 23..0. */
  d |= (descriptor)(limit & 0xFFFF);              /* bits  0..15: limit 15..0 */
  d |= (descriptor)(base & 0xFFFFFF) << 16;       /* bits 16..39: base 23..0 */

  /* The high dword: access, limit 19..16, flags, base 31..24. */
  d |= (descriptor)access << 40;                  /* bits 40..47: access byte */
  d |= (descriptor)((limit >> 16) & 0xF) << 48;   /* bits 48..51: limit 19..16 */
  d |= (descriptor)(flags & 0xF) << 52;           /* bits 52..55: flags nibble */
  d |= (descriptor)(base >> 24) << 56;            /* bits 56..63: base 31..24 */

  self->table[index] = d;
}

/* A selector is the descriptor's byte offset (index * 8) in bits 15..3,
 * the table indicator in bit 2 (clear here: GDT) and the RPL in bits 1..0. */
uint16_t desc_table::Selector(int index, int rpl) const
{
  return (uint16_t)((index << 3) | (rpl & 3));
}

object gdt inherits desc_table
{
  descriptor entries[GDT_ENTRIES];

  methods
  {
    void Init(void);             /* the four flat segments and TSS slots empty */
    void Load(void);             /* lgdt, then reload every segment register */
  };
};

void gdt::Init(void)
{
  self->table = self->entries;
  self->count = GDT_ENTRIES;

  /* Entry 0 is never valid; the four flat segments differ only in privilege and whether they execute. */
  self@Set(GDT_NULL, 0, 0, 0, 0);
  self@Set(GDT_KERNEL_CODE, 0, 0xFFFFF, (SEG_PRESENT | SEG_DPL0 | SEG_CODE_DATA | SEG_EXEC | SEG_RW), (FLAG_GRAN_4K | FLAG_32BIT));
  self@Set(GDT_KERNEL_DATA, 0, 0xFFFFF, (SEG_PRESENT | SEG_DPL0 | SEG_CODE_DATA | SEG_RW), (FLAG_GRAN_4K | FLAG_32BIT));
  self@Set(GDT_USER_CODE, 0, 0xFFFFF, (SEG_PRESENT | SEG_DPL3 | SEG_CODE_DATA | SEG_EXEC | SEG_RW), (FLAG_GRAN_4K | FLAG_32BIT));
  self@Set(GDT_USER_DATA, 0, 0xFFFFF, (SEG_PRESENT | SEG_DPL3 | SEG_CODE_DATA | SEG_RW), (FLAG_GRAN_4K | FLAG_32BIT));
}

typedef struct gdt_descriptor {
  uint16_t limit;
  uint32_t offset;
} __attribute__((packed)) gdt_descriptor;

void gdt::Load(void)
{
  gdt_descriptor descriptor = {
    .limit = (uint16_t)sizeof self->entries - 1,
    .offset = (uint32_t)(uintptr_t)self->entries,
  };

  /* cpu_lgdt also reloads CS (via a far return) and the data segments. */
  cpu_lgdt(&descriptor,
    self@Selector(GDT_KERNEL_CODE, 0),
    self@Selector(GDT_KERNEL_DATA, 0));
}

typedef struct tss_image
{
  uint32_t link;
  uint32_t esp0, ss0;
  uint32_t esp1, ss1;
  uint32_t esp2, ss2;
  uint32_t cr3, eip, eflags;
  uint32_t eax, ecx, edx, ebx, esp, ebp, esi, edi;
  uint32_t es, cs, ss, ds, fs, gs;
  uint32_t ldtr;
  uint16_t trap, iomap_base;
} tss_image;

object tss
{
  tss_image image;
  uint16_t selector;                      /* its slot in the GDT */

  methods
  {
    void Init(gdt *g, uint16_t ss0, uint32_t esp0);
    void Load(void);                    /* ltr */
  };
};

void tss::Init(gdt *g, uint16_t ss0, uint32_t esp0)
{
  /* An I/O map base at or past the segment limit means there is no I/O
   * map, so every port is off limits to ring 3. */
  self->image = (tss_image){
    .ss0 = ss0,
    .esp0 = esp0,
    .iomap_base = sizeof(tss_image),
  };

  /* A TSS is reached through a system descriptor in the GDT. */
  g@Set(GDT_TSS, (uint32_t)(uintptr_t)&self->image, sizeof(tss_image) - 1, (SEG_PRESENT | SEG_DPL0 | SEG_SYS_TSS32), FLAGS_SYSTEM);
  self->selector = g@Selector(GDT_TSS, 0);
}

void tss::Load(void)
{
  cpu_ltr(self->selector);
}

static gdt *setup_segments(void)
{
  static create(gdt, g);
  static create(tss, t);

  /* The TSS takes a slot in the GDT, so the GDT comes first.
   * The TSS names the stack the CPU switches to on entry to ring 0: the
   * boot stack, addressed through the kernel data segment at RPL 0. */
  g@Init();
  t@Init(g, g@Selector(GDT_KERNEL_DATA, 0), (uint32_t)(uintptr_t)stack_top);

  g@Load();
  t@Load();

  return g;
}
```