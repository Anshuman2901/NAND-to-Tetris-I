# ETCCNT301: Capstone Viva Preparation Guide (5 Minutes)

**Student Name:** Anshuman Jha  
**Roll Number:** `2501010110`  
**Personal Number ($K$):** `10`  

---

## 1. Quick Summary of Your Parameters
- **Roll Number:** `2501010110` → Last 2 digits give **$K = 10$**.
- **Box Start Row:** Row $K = 10$.
- **Box Height:** $20$ rows (Row 10 to Row 29).
- **Box Width:** $16 \times ((K \bmod 4) + 1) = 16 \times ((10 \bmod 4) + 1) = 16 \times 3 = 48$ pixels ($3$ words per row).
- **Screen Start Address:** `SCREEN + 32 * 10` = `16384 + 320 = 16704`.
- **Assembler Feature ($K \bmod 3$):** $10 \bmod 3 = 1$ → Print clear error message with line number (e.g. `Line 7: invalid instruction`) instead of crashing.

---

## 2. On-the-Spot Code Modifications (Expected Viva Tasks)

### Question: "Move the box down by 5 rows" (or change starting position)
In [Box.asm](file:///c:/Users/Acer/OneDrive/Desktop/Capstone%20Anshuman/Capstone%20Anshuman/Project%20Files/Box.asm#L28):
- Current code:
  ```asm
  @16704          // Row 10 start address: 16384 + 32 * 10
  D=A
  @row_addr
  M=D
  ```
- To move down by 5 rows (Row 15):
  New address = `16384 + 32 * 15 = 16864`.
  Change `@16704` to `@16864`.

### Question: "Make the box taller / shorter"
In [Box.asm](file:///c:/Users/Acer/OneDrive/Desktop/Capstone%20Anshuman/Capstone%20Anshuman/Project%20Files/Box.asm#L33):
- Current code:
  ```asm
  @20             // BOX_HEIGHT = 20 rows
  D=A
  @row_count
  M=D
  ```
- Change `@20` to the new height requested (e.g., `@30` for 30 rows).

### Question: "Make the box wider / narrower"
In [Box.asm](file:///c:/Users/Acer/OneDrive/Desktop/Capstone%20Anshuman/Capstone%20Anshuman/Project%20Files/Box.asm#L49):
- Current code:
  ```asm
  @3              // 3 words = 48 pixels
  D=A
  @col_count
  M=D
  ```
- Change `@3` to `@4` (for 64 pixels) or `@2` (for 32 pixels).

---

## 3. Likely Viva Questions & Instant Answers

1. **How does the CPU differentiate between an A-instruction and a C-instruction?**
   - *Answer:* Through bit 15 (`instruction[15]`). If bit 15 is `0`, it is an A-instruction and loaded into the A-Register. If bit 15 is `1`, it is a C-instruction decoded into ALU control bits, destination register enables, and jump conditions.

2. **How does Memory mapping work in Hack?**
   - *Answer:* 
     - `0x0000 - 0x3FFF` (0 to 16383): RAM16K (`address[14] == 0`)
     - `0x4000 - 0x5FFF` (16384 to 24575): Screen Memory map (`address[14..13] == 10`)
     - `0x6000` (24576): Keyboard register (`address[14..13] == 11`)

3. **How does the Assembler work (Two passes)?**
   - *Answer:*
     - **Pass 1:** Scans the code, strips comments/whitespace, and records label addresses `(LABEL)` into the symbol table without advancing ROM counters.
     - **Pass 2:** Generates 16-bit binary machine code. Encodes A-instructions (allocating RAM addresses 16+ for new variables) and C-instructions.

4. **What mistake did you fix during development?**
   - *Answer:* In `Box.asm`, in `NEXT_ROW`, `M=M+D` was originally used. Hack ALU only supports `M=D+M` (mnemonic order `D+M`). The custom assembler caught this syntax error with line number reporting, and changing it to `M=D+M` fixed the issue.
