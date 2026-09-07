The **PTIMER** (Programmable Timer) block in the NVIDIA NV2A GPU provides high-resolution timekeeping and hardware alarm interrupts for the host system. It consists of a 56-bit internal clock counter driven by the GPU core clock through a programmable fractional frequency divider, exposing 32-bit and 64-bit register interfaces, interrupt masking, and periodic hardware alarm triggering.

---

## Register Interface & Layout

All PTIMER registers reside in the MMIO space starting at base `0x00009000`:

| Register Name           | Offset       | Bit Width | Hardware Mask | Read/Write    | Description                                                                                                      |
|:----------------------- |:------------ |:--------- |:------------- |:------------- |:---------------------------------------------------------------------------------------------------------------- |
| `NV_PTIMER_INTR_0`      | `0x00009100` | 32-bit    | `0x00000011`  | **W1C** (R/W) | Interrupt Pending Status (Bit 0 = Alarm, Bit 4 = Timer). Writing 1 clears the bit; writing 0 has no effect.      |
| `NV_PTIMER_INTR_EN_0`   | `0x00009140` | 32-bit    | `0x00000011`  | R/W           | Interrupt Enable Mask (Bit 0 = Alarm Enable, Bit 4 = Timer Enable).                                              |
| `NV_PTIMER_NUMERATOR`   | `0x00009200` | 32-bit    | `0xFFFFFFFF`  | R/W           | Clock Multiplier (Numerator).                                                                                    |
| `NV_PTIMER_DENOMINATOR` | `0x00009210` | 32-bit    | `0xFFFFFFFF`  | R/W           | Clock Divisor (Denominator).                                                                                     |
| `NV_PTIMER_TIME_0`      | `0x00009400` | 32-bit    | `0xFFFFFFE0`  | R/W           | Timer Low: bits [31:0] of the composite 61-bit register time. Bits [4:0] are hardwired to 0.                     |
| `NV_PTIMER_TIME_1`      | `0x00009410` | 32-bit    | `0x1FFFFFFF`  | R/W           | Timer High: bits [60:32] of the composite register time (29-bit epoch counter). Bits [31:29] are hardwired to 0. |
| `NV_PTIMER_ALARM_0`     | `0x00009420` | 32-bit    | `0xFFFFFFE0`  | R/W           | Alarm Comparator Target. Bits [4:0] are hardwired to 0.                                                          |

---

## Clock Scaling & Frequency Conversion

The PTIMER clock frequency is derived from the GPU core clock frequency ($F_{\text{NVCLK}}$) scaled by the fractional ratio defined in `NUMERATOR` ($N$) and `DENOMINATOR` ($D$):

$$F_{\text{PTIMER}} = F_{\text{NVCLK}} \times \frac{D}{N}$$

### Standard Xbox Hardware Values

- **Core Clock Frequency ($F_{\text{NVCLK}}$)**: $233.333324\,\text{MHz}$
- **Default Numerator ($N$)**: `56966`
- **Default Denominator ($D$)**: `7629`
- **Effective PTIMER Clock**:
  $$233.333324\,\text{MHz} \times \frac{7629}{56966} \approx 31.25\,\text{MHz} \quad (\text{Internal Counter Ticks})$$

### 32x Internal Counter Shift (Nanosecond Scaling)

The internal hardware counter increments by 1 on each $31.25\,\text{MHz}$ tick. When exposed to the guest through `TIME_0` and `TIME_1`, the internal counter value is **shifted left by 5 bits ($\times 32$)**:

$$F_{\text{REG}} = 31.25\,\text{MHz} \times 32 = 1.000\,\text{GHz} \quad (1.0\,\text{ns per tick})$$

- `TIME_0` increments in steps of $32$ ($0\text{x}20$), meaning bits [4:0] are always 0.
- Reads from `TIME_0` and `TIME_1` directly return time in **nanoseconds**.
- Writing to `TIME_0` masks the incoming value with `0xFFFFFFE0` (clearing bits [4:0]).
- Writing to `TIME_1` masks the incoming value with `0x1FFFFFFF` (clearing bits [31:29]).

---

## Hardware Alarm Comparator Mechanics

### 1. 32-bit Comparator Window

The hardware alarm comparator checks only the lower 32 bits of time against `ALARM_0`:

$$\text{Trigger Condition: } (\text{TIME}_0 \ \&\ 0\text{xFFFFFFE0}) == (\text{ALARM}_0 \ \&\ 0\text{xFFFFFFE0})$$

The hardware comparator does **not** compare against `TIME_1`.

### 2. Automatic Periodic $2^{32}$ Rollover

Because the comparator strictly evaluates `TIME_0 & MASK == ALARM_0 & MASK`:

- Once an alarm matches, the counter continues incrementing.
- If `ALARM_0` is not reprogrammed, the alarm will **automatically re-assert every $2^{32}$ ticks** ($\approx 4.294967\,\text{seconds}$ at $1\,\text{GHz}$).
- A single write to `ALARM_0` acts as a recurring periodic timer with an interval of $2^{32}\,\text{ns} \approx 4.295\,\text{s}$.

### 3. Alarms Set in the Past

If the guest writes an `ALARM_0` value that is less than or equal to the current `TIME_0` ($\text{ALARM}_0 \le \text{TIME}_0$):

- The hardware does **not** fire an immediate interrupt.
- The comparator waits for `TIME_0` to roll over across the full $2^{32}$ counter epoch until `TIME_0` matches `ALARM_0` on the subsequent wrap ($\approx 4.295\,\text{seconds}$ later).

### 4. Unaligned Target Masking

If an unaligned target is written to `ALARM_0` (e.g., `0x0000201F` when `TIME_0` is `0x00002000`):

- Bits [4:0] are masked to 0 on write (`0x0000201F` $\to$ `0x00002000`).
- Because the masked target (`0x2000`) is $\le \text{TIME}_0$ (`0x2000`), the write is treated as past/current and deferred to the next epoch ($+4.295\,\text{s}$), rather than firing immediately as a forward alarm.

### 5. Target `0` as an Active Alarm (No Zero Sentinel)

Writing `0` (`0x00000000`) to `NV_PTIMER_ALARM_0` does **not** disarm or disable the alarm:

- Target value `0` is evaluated as a normal 32-bit comparator threshold.
- When `TIME_0` wraps past `0xFFFFFFFF` across `0`, the comparator detects `(TIME_0 & MASK) == 0` and latches bit 0 of `NV_PTIMER_INTR_0`.
- Emulators or drivers that treat `alarm_time == 0` as a disabled/inactive sentinel (such as xemu's `if (!d->ptimer.alarm_time) return;`) are incorrect; the hardware has no sentinel value that disarms the comparator.

### 6. Unprogrammed Boot State & Absence of a Disarmed State

It appears that the NV2A PTIMER alarm comparator is always active or is activated by the bios during the boot process:

- There is no control bit, sentinel value, or state machine mode that turns off the comparator hardware.
- At power-on or boot before any software reconfigures the timer, `NV_PTIMER_ALARM_0` contains whatever value is left by hardware reset or firmware/dashboard execution.
- Because `TIME_0` is continuously free-running from power-on, `TIME_0` repeatedly crosses this boot target every $\approx 4.295\,\text{seconds}$.
- Even with interrupts disabled (`NV_PTIMER_INTR_EN_0 == 0`), each crossing latches bit 0 of `NV_PTIMER_INTR_0`. Consequently, upon entry to an application's `main()`, **`NV_PTIMER_INTR_0` bit 0 is typically already pending (latched)**.
- Note on nxdk library behavior: During initialization, the `pbkit` library (`pb_init()`) explicitly writes `VIDEOREG(NV_PTIMER_ALARM_0) = 0xFFFFFFFF;`, which the hardware masks to `0xFFFFFFE0`.

---

## Interrupt Delivery & Latching (PMC Hierarchy)

### Interrupt Hierarchy

```
+-------------------------+
|     NV_PTIMER_INTR_0    | (Bit 0: Alarm Pending)
+------------+------------+
             |
             v
+------------+------------+
|   NV_PTIMER_INTR_EN_0   | (Bit 0: Alarm Enable)
+------------+------------+
             | (Pending & Enabled)
             v
+-------------------------+
|      NV_PMC_INTR_0      | (Bit 20: PTIMER Pending in Master Controller)
+------------+------------+
             |
             v
+-------------------------+
|     NV_PMC_INTR_EN_0    | (Bit 0: Master Hardware Interrupt Enable)
+------------+------------+
             | (Pending & Enabled)
             v
+-------------------------+
|   PCI IRQ Line (INTA)   | -> Host CPU (IRQ 3)
+-------------------------+
```

### Key Semantics

1. **Latching While Masked**:
   When `NV_PTIMER_INTR_EN_0` is 0 (disabled), alarm match events still set bit 0 in `NV_PTIMER_INTR_0`.
2. **Immediate Assertion on Unmask**:
   Writing `NV_PTIMER_INTR_EN_0 = 1` while `NV_PTIMER_INTR_0` has bit 0 asserted immediately propagates the interrupt through `NV_PMC_INTR_0` and asserts the PCI IRQ line to the CPU.
3. **Write-1-to-Clear (W1C)**:
   - Writing `0` to `NV_PTIMER_INTR_0` preserves existing pending bits.
   - Writing `1` to bit 0 clears the pending alarm interrupt.
4. **Pending Alarm Bit at Boot**:
   Because `TIME_0` runs freely throughout BIOS and bootloader execution while `NV_PTIMER_INTR_EN_0` is 0, the boot alarm target is crossed repeatedly prior to application launch. Consequently, `NV_PTIMER_INTR_0` bit 0 is already latched when an XBE begins execution. Application code must explicitly write `1` to `NV_PTIMER_INTR_0` bit 0 to clear stale boot interrupts before enabling `NV_PTIMER_INTR_EN_0`.
