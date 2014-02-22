Specifications for the Cuilien VM.


## Type definitions

|Type              | Size   |
|------------------|--------|
|WORD, LONG, INT   | 32 bit |
|SHORT             | 16 bit |
|BYTE              |  8 bit |
|NIBBLE            |  4 bit |


## Instruction layout

Each instruction has the following components, whether it uses it or not:

`[16 bit operation] [8 bit operand#1 flags] [8 bit operand#2 flags] [32 bit operand#1] [32 bit operand#2]`

Thus, every instruction has a size of 64 bits (8 bytes).

The flag field contains the following bits:

| Bit   | Meaning     |
|:-----:|-------------|
| 7     | register    |
| 6     | dereference |
| 5     | high short  |
| 4     | low short   |
| 3     | high byte   |
| 2     | low byte    |
| 1 & 0 | size<br>**11**: word<br>**01**: short<br>**00**: byte |

Note that the size field can be interpreted as `size_in_bytes - 1`.


## Registers

The VM has 4 word-sized (32 bit) registers: **A**, **B**, **C** and **D**. Individual bytes of the registers can be accessed using the format below.

(X = A, B, C or D)

```
-------------------------------------
|                 X                 |
|-----------------------------------|
|       XH        |       XL        |
|-----------------------------------|
|  XHH   |  XHL   |  XLH   |  XLL   |
-------------------------------------
```


## Memory

Every memory object consists of 2³² bytes of potential virtual memory. However, no memory is actually allocated on the host machine until its page is accessed. A page is a continuous block of 1024 bytes, with which is associated 3 permission bits: **read**, **write**, and **execute**. The execution bit requires the read bit to be effective.

When a process accesses (reads or writes) a memory address, the memory unit translates the virtual address to a "physical" one (of course, the "physical" address is also virtual on the host machine, in most cases) by calculating the page ID (`floor(addr / page_size)`) and then finding the page information about that page in the page table. The page table contains entries for all the mapped pages - that is permission bits and physical address.

If the addressed page is already mapped, the memory unit proceeds by validating permissions by comparing the page's permission bits to the permissions required by the operation (reading, writing, or reading+executing).

If the addressed page is *not* mapped, the the memory unit's pagefault routine is called, which attempts to allocate a new page. As long as the host system has enough free memory and the operation doesn't mean exceeding the set memory limit, this operation shall be successful. Pages allocated by the pagefault routine always have all 3 permission bits set.

This address translation currently has to be done for each byte accessed, in order to allow reading values across page boundaries. Caching and the use of a hash table as page table could help to mitigate the performance hit caused by this, but neither are currently in use.

The memory is layed out as little endian.


## Instructions

 OpCode | Mnemonic | Description
:------:|----------|-------------
  0000  | **NOP**  | Does nothing
  0001  | **HALT** | Kills the process
  0002  | **INT**  | Interrupt call
  0003  | **MOV**  | Moves memory from one address/register to another