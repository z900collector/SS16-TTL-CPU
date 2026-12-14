Q. Can a 16-bit ttl based ALU using the 74f153 mux provide both logic operations in one mux and shift / rotate operations in the other mux within the same chip while selecting which overall type of operation is required using the enable lines. Can you also output an svg diagram of it please.

A.
Yes, this is not only possible—it is one of the cleanest, most classic hardware design tricks in TTL CPU architecture.

The **74F153** is a dual 4-to-1 multiplexer. Because each of the two 4-to-1 muxes inside a single 16-pin DIP package has its own **independent active-low Enable pin ($\overline{1G}$ and $\overline{2G}$)** while sharing the two Select lines ($S_1, S_0$), you can assign **Mux 1** to generate arbitrary 2-variable boolean logic and **Mux 2** to handle single-bit shifting/rotating, then wire-OR (or diode-OR / totem-pole OR) their outputs together for each bit slice.

---

### How the Bit-Slice Architecture Works

To build a 16-bit unit, you use **sixteen 74F153 chips** (one per bit $i$, from $0$ to $15$).

#### 1. Shared Select Lines ($S_1, S_0$)

In a 74F153, both multiplexers share the same $S_1$ and $S_0$ control inputs.

* When **Logic Mode** is active ($\overline{1G} = 0, \overline{2G} = 1$), $S_1$ and $S_0$ are driven by the two operand bits **$A_i$ and $B_i$**.
* When **Shift/Rotate Mode** is active ($\overline{1G} = 1, \overline{2G} = 0$), $S_1$ and $S_0$ are driven by a **2-bit Shift Opcode** ($OP_1, OP_0$).

*(Note: A single quad 2-to-1 mux like a **74F157** at the control level can switch $S_1, S_0$ between $[A_i, B_i]$ and $[OP_1, OP_0]$ across all 16 chips simultaneously).*

#### 2. Mux 1: Programmable Logic Unit ($\overline{1G}$)

By feeding the operand bits $A_i$ and $B_i$ into $S_1$ and $S_0$, Mux 1 acts as a **4-bit Lookup Table (LUT)**. The four data inputs ($1C_0, 1C_1, 1C_2, 1C_3$) become a 4-bit function control bus ($F_0$–$F_3$) shared across all 16 chips:

* **AND ($A \cdot B$):** $F = 1000_2$ ($1C_3=1$, others $0$)
* **OR ($A + B$):** $F = 1110_2$ ($1C_0=0$, others $1$)
* **XOR ($A \oplus B$):** $F = 0110_2$ ($1C_1=1, 1C_2=1$, others $0$)
* **NOT A ($\overline{A}$):** $F = 0011_2$ ($1C_0=1, 1C_1=1$, others $0$)

#### 3. Mux 2: 4-Way Shifter / Rotator ($\overline{2G}$)

When $\overline{2G}$ is pulled low, $S_1$ and $S_0$ select between four routing paths connected to the $2C_0$–$2C_3$ inputs of bit $i$:

* **$2C_0$ (Pass / No Shift):** Connected to $A_i$
* **$2C_1$ (Shift/Rotate Left):** Connected to $A_{i-1}$ (with $A_{15}$ or $0$ fed into bit $0$)
* **$2C_2$ (Shift/Rotate Right):** Connected to $A_{i+1}$ (with $A_0$, $A_{15}$, or $0$ fed into bit $15$)
* **$2C_3$ (Byte Swap / Zero / Carry):** Connected to $A_{(i+8)\bmod 16}$ for instant 8-bit byte swapping, or tied to $0$/Carry.

---

### Crucial Hardware Caveat: Combining $1Y$ and $2Y$

The standard **74F153** has **totem-pole (push-pull) outputs**, *not* open-collector or tri-state outputs. When a mux is disabled ($\overline{G} = \text{HIGH}$), its output is actively driven **LOW (0V)**, not high-impedance (Hi-Z).

* **Do NOT tie $1Y$ and $2Y$ directly together**, or the enabled chip driving HIGH will fight the disabled chip driving LOW.
* **The Clean TTL Fix:** Because the disabled output sits cleanly at logic `0`, you simply combine $1Y$ and $2Y$ through a **2-input OR gate** (e.g., four **74F32** quad OR chips for 16 bits). Since the disabled mux always outputs `0`, $Y_{\text{out}} = 1Y + 2Y$ passes the active mux's output completely unaltered.

---

### Chip Count for Full 16-Bit Logic + Shifter Unit

* **16 × 74F153:** Core bit-slice Logic LUT & 4-way Shifter/Rotator.
* **4 × 74F32:** Quad 2-input OR gates to merge $1Y$ and $2Y$ without totem-pole contention.
* **8 × 74F157:** Quad 2-to-1 muxes to switch $S_1, S_0$ per bit between $[A_i, B_i]$ and $[OP_1, OP_0]$ *(Note: you can cut this down to **1 × 74F157** if you use a dedicated shifter chip instead, or keep the 8 × 74F157s if you also use them to select between Adder output and Logic/Shift output).*


# PART 2 - Bit 0 and Bit 15 

To support all six shift and rotate variants (**LSL, LSR, ASR, ROL, ROR, RCL, RCR**) without complicating the middle 14 bit-slices ($i = 1 \dots 14$), you only need to add **one single 74F153 chip** at the boundary to generate two serial shift-in signals: **`SHIFT_IN_LSB`** (fed into bit 0's left-shift input $2C_1$) and **`SHIFT_IN_MSB`** (fed into bit 15's right-shift input $2C_2$).

Because the 74F153 is a *dual* 4-to-1 multiplexer, **Mux 1** handles the bit 0 boundary (`SHIFT_IN_LSB`) and **Mux 2** handles the bit 15 boundary (`SHIFT_IN_MSB`) inside a single 16-pin package.

---

### 1. Boundary Mux Truth Table (Single `74F153`)

Both halves of the boundary `74F153` share a 2-bit boundary mode select ($B_1, B_0$) from your instruction decoder, while the main shifter selects direction ($OP_1, OP_0$: Left vs. Right):

| Boundary Select ($B_1, B_0$) | Mux 1 Output (`SHIFT_IN_LSB` $\rightarrow$ Bit 0 $2C_1$) | Mux 2 Output (`SHIFT_IN_MSB` $\rightarrow$ Bit 15 $2C_2$) | Resulting Instruction (Left / Right) |
| --- | --- | --- | --- |
| **`00` (Zero Fill)** | `0` (GND) | `0` (GND) | **LSL** (Left) / **LSR** (Right) |
| **`01` (Arithmetic)** | `0` (GND) | $A_{15}$ (Sign bit) | **ASL** (Left) / **ASR** (Right) |
| **`10` (Circular Rotate)** | $A_{15}$ (Wrap MSB) | $A_0$ (Wrap LSB) | **ROL** (Left) / **ROR** (Right) |
| **`11` (Rotate w/ Carry)** | $C_{\text{in}}$ (Carry Flag) | $C_{\text{in}}$ (Carry Flag) | **RCL** (Left) / **RCR** (Right) |

*(Note: Arithmetic Shift Left **ASL** is identical to **LSL** in two's complement—shifting `0` into bit 0—so `01` works identically for both directions).*

---

### 2. Carry-Out ($C_{\text{out}}$) Selection

During any shift or rotate operation, the bit shifted *off the edge* must update the processor's Carry flag ($C_{\text{out}}$):

* **Left Shift / Rotate (`LSL`, `ROL`, `RCL`):** $C_{\text{out}} = A_{15}$
* **Right Shift / Rotate (`LSR`, `ASR`, `ROR`, `RCR`):** $C_{\text{out}} = A_0$

You can generate $C_{\text{out}}$ using a single spare 2-to-1 multiplexer (e.g., one section of a **74F157**) controlled by the shift direction bit ($OP_1 = 0$ selects $A_{15}$ for Left; $OP_1 = 1$ selects $A_0$ for Right).

---

### Timing & Fan-Out Check for 25 MHz Operation

* **Zero Critical-Path Penalty:** Because the boundary `74F153` receives $A_0$, $A_{15}$, and $C_{\text{in}}$ directly from the input registers at the start of the clock cycle, its outputs settle ($\approx 4.5\text{ ns}$) *in parallel* while the `74F157` muxes steer the select lines ($S_1, S_0$) into the 16 bit-slice `74F153`s.
* **Fan-Out on $A_{15}$:** Notice that $A_{15}$ drives Bit 15's own pass-through ($2C_0$), Bit 14's right-shift ($2C_2$), Bit 7's byte-swap ($2C_3$), Boundary Mux 1 ($1C_2$), Boundary Mux 2 ($2C_1$), and the $C_{\text{out}}$ mux—6 TTL loads total. A standard `74F574` register output easily handles up to 30 `74F` unit loads, so no extra buffering is required.

# Part 3 - FLAGS

To generate **N, Z, C, and V** status flags across both the `74F283` arithmetic path and the `74F153` logic/shift path without violating a **25 MHz (40 ns)** cycle budget, compute **N** and **Z** directly from the final unified ALU result bus ($Y_{15\dots0}$), while selecting **C** and **V** via a multiplexer based on the active ALU functional unit.

---

### 1. Negative (`N`) and Zero (`Z`) Flags — Post-Result Bus

Because `N` and `Z` depend purely on the final 16-bit output word ($Y_{15\dots0}$) regardless of whether the operation was arithmetic, logic, or shift, place their detection logic after the final result multiplexer (`74F157` / `74F257`).

* **Negative (`N`):** Direct wire tap of bit 15 of the final ALU output:

$$N = Y_{15}$$



*(0 ICs, 0 ns delay).*
* **Zero (`Z`):** A 16-input NOR tree across $Y_{15\dots0}$:
* **Stage 1 (4 × `74F02` or 2 × `74F260`):** Use **two `74F260**` (Dual 5-input NOR) packages. Group $Y_{0\dots4}$, $Y_{5\dots9}$, $Y_{10\dots14}$, and $Y_{15}$ (tying unused inputs on the 4th gate to `GND`) to produce four active-high partial-zero signals ($Z_{A}, Z_{B}, Z_{C}, Z_{D}$) in **~4.0 ns**.
* **Stage 2 (1 × `74F21`):** Feed $Z_{A}, Z_{B}, Z_{C}, Z_{D}$ into one half of a **dual 4-input AND gate (`74F21`)**. Output $Z = 1$ if and only if all 16 bits are `0` (**~4.5 ns**).
* *Total Zero-flag propagation delay:* **~8.5 ns** after $Y_{15\dots0}$ settles.



---

### 2. Carry (`C`) and Overflow (`V`) Flags — Unit-Specific

Unlike `N` and `Z`, `C` and `V` have distinct meanings depending on which datapath produced the result. Use a single **`74F153`** (dual 4-to-1 mux) controlled by a 2-bit flag-mode select ($FM_1, FM_0$) to route the appropriate `C` and `V` sources into the status register (`74F574` / `74F377`):

| Flag Mode ($FM_1, FM_0$) | Operation Type | Carry Flag (`C` — Mux 1) | Overflow Flag (`V` — Mux 2) |
| --- | --- | --- | --- |
| **`00`** | **Arithmetic (`74F283`)** | $C_{16}$ (Adder Carry Out) | $V_{\text{arith}}$ (Sign-bit overflow) |
| **`01`** | **Shift / Rotate (`74F153`)** | $C_{\text{shift}}$ ($A_{15}$ if Left, $A_0$ if Right) | $V_{\text{shift}}$ (Single-bit left shift sign change, or `0`) |
| **`10`** | **Bitwise Logic (`74F153`)** | `0` (or hold previous $C_{\text{in}}$) | `0` |
| **`11`** | **Compare / Sub (`74F283`)** | $C_{16}$ (or $\overline{C_{16}}$ for active-high borrow) | $V_{\text{arith}}$ |

---

### 3. Gate-Level Arithmetic Overflow ($V_{\text{arith}}$) Without Internal Carry

A standard 4-bit **`74F283`** fast adder does **not** bring out the internal carry into bit 15 ($C_{15}$), so you cannot use $V = C_{16} \oplus C_{15}$. Instead, compute two's-complement overflow directly from the operand sign bits ($A_{15}, B_{15}$) and the adder's sum sign bit ($S_{15}$):

$$V_{\text{arith}} = (A_{15} \cdot B_{15} \cdot \overline{S_{15}}) + (\overline{A_{15}} \cdot \overline{B_{15}} \cdot S_{15})$$

*(Note: For subtraction $A - B$ implemented via two's complement $A + \overline{B} + 1$, feed the **inverted** $B_{15}$ line—i.e., the actual `B15_EFF` input entering the top `74F283`—into the overflow circuit so the exact same formula works for both `ADD` and `SUB`).*

#### Minimum-IC Implementation (`74F86` + `74F08`):

Rewriting the equation in XOR form cuts the logic down to **two gates**:

$$V_{\text{arith}} = (A_{15} \oplus S_{15}) \cdot (\overline{A_{15} \oplus B_{15\text{,eff}}})$$

1. **Gate 1 (`74F86` Quad XOR):** Compute $X_1 = A_{15} \oplus S_{15}$ (did the result sign flip relative to $A$?).
2. **Gate 2 (`74F86` Quad XOR):** Compute $X_2 = A_{15} \oplus B_{15\text{,eff}}$ (were the two effective input signs different?).
3. **Gate 3 (`74F04` Inverter + `74F08` AND):** Compute $V_{\text{arith}} = X_1 \cdot \overline{X_2}$ (**~7.5 ns** after $S_{15}$ settles).

*(Optional Shift Overflow $V_{\text{shift}}$: On Z80/68k-style single-bit arithmetic left shifts (`ASL`/`SLA`), overflow occurs if the sign bit changes: $V_{\text{shift}} = A_{15} \oplus A_{14}$, which reuses a third XOR gate in the same `74F86` package).*

---

### 4. NZCV Flag Architecture Schematic

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 820 540" width="100%" height="100%" style="background-color:#0f172a; font-family: &#39;Segoe UI&#39;, Roboto, Helvetica, Arial, sans-serif;">
  <defs>
    <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#94a3b8" />
    </marker>
    <marker id="arrow-cyan" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#38bdf8" />
    </marker>
    <marker id="arrow-amber" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#fbbf24" />
    </marker>
    <marker id="arrow-emerald" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#34d399" />
    </marker>
    <marker id="arrow-rose" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1 L 10 5 L 0 9 z" fill="#f43f5e" />
    </marker>
  </defs>

  
  <text x="410" y="28" fill="#f8fafc" font-size="17" font-weight="bold" text-anchor="middle">16-Bit TTL ALU — NZCV Status Flag Generation (74F-Series)</text>
  <text x="410" y="46" fill="#94a3b8" font-size="11" text-anchor="middle">Post-Mux N &amp; Z Detection • Dedicated 74F153 C/V Flag Router • Sign-Comparison V_arith</text>

  
  <rect x="25" y="62" width="770" height="150" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5" />
  <text x="40" y="82" fill="#38bdf8" font-size="12" font-weight="bold">1. Negative (N) &amp; Zero (Z) Flags — Driven by Unified Result Bus Y[15:0]</text>

  
  <text x="45" y="108" fill="#e2e8f0" font-size="11" font-weight="bold">Result Bit Y15</text>
  <line x1="135" y1="104" x2="670" y2="104" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#arrow-cyan)" />
  <text x="680" y="108" fill="#38bdf8" font-size="12" font-weight="bold">N (Negative)</text>

  
  <g font-size="10" fill="#cbd5e1">
    <text x="45" y="135">Y[4:0]</text>
    <line x1="85" y1="131" x2="145" y2="131" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arrow)" />
    <rect x="148" y="121" width="95" height="20" rx="3" fill="#0f172a" stroke="#38bdf8" stroke-width="1.2" />
    <text x="195" y="134" fill="#38bdf8" text-anchor="middle">74F260 (NOR5)</text>

    <text x="45" y="158">Y[9:5]</text>
    <line x1="85" y1="154" x2="145" y2="154" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arrow)" />
    <rect x="148" y="144" width="95" height="20" rx="3" fill="#0f172a" stroke="#38bdf8" stroke-width="1.2" />
    <text x="195" y="157" fill="#38bdf8" text-anchor="middle">74F260 (NOR5)</text>

    <text x="45" y="181">Y[14:10]</text>
    <line x1="92" y1="177" x2="145" y2="177" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arrow)" />
    <rect x="148" y="167" width="95" height="20" rx="3" fill="#0f172a" stroke="#38bdf8" stroke-width="1.2" />
    <text x="195" y="180" fill="#38bdf8" text-anchor="middle">74F260 (NOR5)</text>

    <text x="45" y="202">Y15 + 0000</text>
    <line x1="105" y1="198" x2="145" y2="198" stroke="#94a3b8" stroke-width="1.5" marker-end="url(#arrow)" />
    <rect x="148" y="188" width="95" height="20" rx="3" fill="#0f172a" stroke="#38bdf8" stroke-width="1.2" />
    <text x="195" y="201" fill="#38bdf8" text-anchor="middle">74F260 (NOR5)</text>
  </g>

  
  <line x1="243" y1="131" x2="345" y2="152" stroke="#38bdf8" stroke-width="1.2" />
  <line x1="243" y1="154" x2="345" y2="160" stroke="#38bdf8" stroke-width="1.2" />
  <line x1="243" y1="177" x2="345" y2="168" stroke="#38bdf8" stroke-width="1.2" />
  <line x1="243" y1="198" x2="345" y2="176" stroke="#38bdf8" stroke-width="1.2" />

  <rect x="348" y="144" width="110" height="40" rx="4" fill="#0f172a" stroke="#34d399" stroke-width="1.5" />
  <text x="403" y="162" fill="#34d399" font-size="11" font-weight="bold" text-anchor="middle">74F21 (AND4)</text>
  <text x="403" y="176" fill="#94a3b8" font-size="9" text-anchor="middle">t_pd ~ 8.5 ns total</text>

  <line x1="458" y1="164" x2="670" y2="164" stroke="#34d399" stroke-width="1.8" marker-end="url(#arrow-emerald)" />
  <text x="680" y="168" fill="#34d399" font-size="12" font-weight="bold">Z (Zero)</text>

  
  <rect x="25" y="226" width="770" height="295" rx="8" fill="#1e293b" stroke="#334155" stroke-width="1.5" />
  <text x="40" y="246" fill="#fbbf24" font-size="12" font-weight="bold">2. Arithmetic Overflow (V_arith) &amp; Carry / Overflow Routing (74F153)</text>

  
  <rect x="40" y="262" width="275" height="175" rx="6" fill="#0f172a" stroke="#475569" stroke-width="1.2" />
  <text x="177" y="280" fill="#f43f5e" font-size="11" font-weight="bold" text-anchor="middle">Two's-Complement V_arith Generator</text>

  <text x="50" y="306" fill="#cbd5e1" font-size="10">A15, S15</text>
  <line x1="98" y1="302" x2="125" y2="302" stroke="#94a3b8" stroke-width="1.3" marker-end="url(#arrow)" />
  <rect x="128" y="290" width="72" height="24" rx="3" fill="#1e293b" stroke="#f43f5e" stroke-width="1.2" />
  <text x="164" y="306" fill="#f43f5e" font-size="10" text-anchor="middle">74F86 XOR</text>

  <text x="50" y="346" fill="#cbd5e1" font-size="10">A15, B15_eff</text>
  <line x1="112" y1="342" x2="125" y2="342" stroke="#94a3b8" stroke-width="1.3" marker-end="url(#arrow)" />
  <rect x="128" y="330" width="72" height="24" rx="3" fill="#1e293b" stroke="#f43f5e" stroke-width="1.2" />
  <text x="164" y="346" fill="#f43f5e" font-size="10" text-anchor="middle">74F86 XNOR*</text>

  <line x1="200" y1="302" x2="225" y2="316" stroke="#f43f5e" stroke-width="1.3" />
  <line x1="200" y1="342" x2="225" y2="328" stroke="#f43f5e" stroke-width="1.3" />
  <rect x="225" y="308" width="75" height="28" rx="3" fill="#1e293b" stroke="#f43f5e" stroke-width="1.5" />
  <text x="262" y="326" fill="#f43f5e" font-size="10" font-weight="bold" text-anchor="middle">74F08 AND</text>

  <text x="177" y="380" fill="#94a3b8" font-size="9.5" text-anchor="middle">V = (A15 ⊕ S15) · ~(A15 ⊕ B15_eff)</text>
  <text x="177" y="395" fill="#94a3b8" font-size="9.5" text-anchor="middle">*B15_eff = ~B15 during SUB/CMP</text>
  <text x="177" y="410" fill="#94a3b8" font-size="9.5" text-anchor="middle">XNOR uses 74F86 + 74F04 (or 74F266)</text>

  
  <rect x="405" y="255" width="190" height="36" rx="4" fill="#0f172a" stroke="#475569" stroke-width="1.2" />
  <text x="500" y="271" fill="#e2e8f0" font-size="10" font-weight="bold" text-anchor="middle">Flag Select (FM1, FM0)</text>
  <text x="500" y="284" fill="#94a3b8" font-size="9" text-anchor="middle">00: Add | 01: Shift | 10: Logic | 11: Sub</text>
  <line x1="485" y1="291" x2="485" y2="310" stroke="#e2e8f0" stroke-width="1.3" marker-end="url(#arrow)" />
  <line x1="515" y1="291" x2="515" y2="310" stroke="#e2e8f0" stroke-width="1.3" marker-end="url(#arrow)" />

  
  <rect x="395" y="312" width="210" height="195" rx="6" fill="#0f172a" stroke="#fbbf24" stroke-width="1.8" />
  <text x="500" y="330" fill="#fbbf24" font-size="12" font-weight="bold" text-anchor="middle">74F153 (Flag Router)</text>

  
  <text x="500" y="348" fill="#38bdf8" font-size="10.5" font-weight="bold" text-anchor="middle">MUX 1: Carry Flag (C)</text>
  <g font-size="9.5" fill="#cbd5e1">
    <text x="388" y="365" text-anchor="end">C16 (Adder)</text>
    <line x1="391" y1="362" x2="395" y2="362" stroke="#38bdf8" stroke-width="1.5" />
    <text x="403" y="365">1C0</text>

    <text x="388" y="380" text-anchor="end">C_shift</text>
    <line x1="391" y1="377" x2="395" y2="377" stroke="#38bdf8" stroke-width="1.5" />
    <text x="403" y="380">1C1</text>

    <text x="388" y="395" text-anchor="end">0 (Logic)</text>
    <line x1="391" y1="392" x2="395" y2="392" stroke="#38bdf8" stroke-width="1.5" />
    <text x="403" y="395">1C2</text>

    <text x="388" y="410" text-anchor="end">~C16 (Borrow)</text>
    <line x1="391" y1="407" x2="395" y2="407" stroke="#38bdf8" stroke-width="1.5" />
    <text x="403" y="410">1C3</text>
  </g>
  <line x1="605" y1="385" x2="670" y2="385" stroke="#fbbf24" stroke-width="1.8" marker-end="url(#arrow-amber)" />
  <text x="680" y="389" fill="#fbbf24" font-size="12" font-weight="bold">C (Carry)</text>

  <line x1="405" y1="418" x2="595" y2="418" stroke="#334155" stroke-width="1" stroke-dasharray="4,4" />

  
  <text x="500" y="434" fill="#f43f5e" font-size="10.5" font-weight="bold" text-anchor="middle">MUX 2: Overflow Flag (V)</text>
  <line x1="300" y1="322" x2="322" y2="322" stroke="#f43f5e" stroke-width="1.5" />
  <line x1="322" y1="322" x2="322" y2="450" stroke="#f43f5e" stroke-width="1.5" />
  <line x1="322" y1="450" x2="393" y2="450" stroke="#f43f5e" stroke-width="1.5" marker-end="url(#arrow-rose)" />

  <g font-size="9.5" fill="#cbd5e1">
    <text x="388" y="453" text-anchor="end">V_arith</text>
    <text x="403" y="453">2C0</text>

    <text x="388" y="468" text-anchor="end">A15 ⊕ A14 (ASL)</text>
    <text x="403" y="468">2C1</text>

    <text x="388" y="483" text-anchor="end">0 (Logic)</text>
    <text x="403" y="483">2C2</text>

    <text x="388" y="498" text-anchor="end">V_arith (Sub)</text>
    <text x="403" y="498">2C3</text>
  </g>
  <line x1="605" y1="472" x2="670" y2="472" stroke="#f43f5e" stroke-width="1.8" marker-end="url(#arrow-rose)" />
  <text x="680" y="476" fill="#f43f5e" font-size="12" font-weight="bold">V (Overflow)</text>
</svg>
```

---

### 5. Critical-Path Timing Budget at 25 MHz (40 ns Period)

Flags settle *after* the ALU result, making the **Zero (`Z`) flag** the slowest path in the entire processor:

| Pipeline / Datapath Stage | IC Used | Max `74F` Delay |
| --- | --- | --- |
| Input Register Clock-to-Q | `74F574` | ~6.5 ns |
| 16-bit Ripple/Carry-Lookahead Add (`74F283` × 4) | `74F283` | ~14.5 ns |
| Unified ALU Result Mux (`74F157` × 4) | `74F157` | ~5.0 ns |
| Zero Flag Stage 1 (5-input NOR) | `74F260` | ~4.5 ns |
| Zero Flag Stage 2 (4-input AND) | `74F21` | ~5.0 ns |
| Status Register Setup Time | `74F574` | ~2.0 ns |
| **Total Critical Path (`Z` Flag)** |  | **~37.5 ns** ($\le 40\text{ ns}$ @ 25 MHz) |

*Tip:* If you want extra timing margin above 25 MHz (or to absorb PCB trace capacitance), use a **`74F182`** Lookahead Carry Generator across the four `74F283` adders—that trims ~5 ns off the adder stage, giving you ~7.5 ns of comfortable slack.



