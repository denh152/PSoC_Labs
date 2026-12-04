# Lab 3 – I2C master (SCB) in PSoC 4: bus scanner and digital sensors

**Student:** Denys Hutsul, 4th year, Computer Engineering  
**Variant:** 5 (I2C 100 kbit/s, LSM6DS3TR-C, real rate of new accelerometer data, ODR 26 Hz)  
**Board:** Smart_safe (PSoC 4, CY8C4245AXI-483) with LSM6DS3TR-C, LIS3MDL, BMP280 and an LCD1602 behind a PCF8574  
**IDE:** PSoC Creator 4.4

> **Status:** the projects are built and ready to be programmed. The measurements on the board
> (terminal log, Saleae Logic captures) are not done yet – the corresponding cells below are marked
> *to be measured* and will be filled in after the lab session.

## Goal

Learn how the I2C bus works and how to configure the SCB block as an I2C master in PSoC Creator 4.4,
scan the bus, read and write the registers of digital sensors, and use the Saleae Logic analyzer to
decode the transactions and measure their timing.

## Variant data

| Part of the work | IMO | I2C data rate | Devices | Topic |
|:-----------------|:---:|:-------------:|:--------|:------|
| Base part (steps 1–9) | 24 MHz | 100 kbit/s | LSM6DS3TR-C, LIS3MDL, BMP280, PCF8574 | scanner, device IDs, sensor drivers |
| Experiments (step 10) | 24 MHz | 100 / 400 kbit/s | the same | bus speed, wrong address, write without a register, repeated start |
| Variant 5 | 24 MHz | 100 kbit/s | LSM6DS3TR-C | ODR 26 Hz: real rate of new data |

## Repository layout

```
lab03_Hutsul/
├── task1/            I2C bus scanner (step 4)
├── task2/            transport layer with error handling, bus scanner, device IDs,
│                     drivers of the three sensors (steps 6–8) and switches for the step 10 experiments
├── task3/            variant 5: real output data rate of the accelerometer
│   ├── lab3.cywrk
│   └── lab3.cydsn/   lab3.cyprj, lab3.cydwr, TopDesign/TopDesign.cysch, main.c
├── images/           screenshots used in this report
├── .gitignore        build output and generated code are not committed
└── README.md         this report
```

The schematic and the pin assignment are identical in all three tasks; only `main.c` differs.

## How to run

1. Open `taskN/lab3.cywrk` in PSoC Creator 4.4 and press **Build → Build lab3** (`Shift+F6`).
2. On the board enable the I2C pull-up resistors and set the switch that routes P2[7] to the UART of
   the programmer. Connect the board over USB and press **Debug → Program** (`Ctrl+F5`).
3. Find the *KitProg USB-UART* COM port in Device Manager and open a terminal: **115200**, 8 data bits,
   no parity, 1 stop bit, no flow control. The board only transmits.
4. Press the reset button: the log starts with `=== Lab_3 I2C ===` (task2, task3) or `Scan 0x08..0x77` (task1).
5. Saleae Logic channels: D4 → P4_0 (SCL), D5 → P4_1 (SDA), D6 → P0_2 (`Pin_Mark`), GND → GND;
   optionally D7 → P2_7 (log, Async Serial 115200). I2C analyzer: SCL = channel 4, SDA = channel 5,
   7-bit address format; sample rate ≥ 10 MS/s; trigger on the rising edge of D6.

---

## Task 1 – Project, components and the bus scanner

### Clocks

The project was created from the previous lab; the old components were removed from the schematic.
The clock tree is **IMO = HFCLK = SysClk = 24 MHz**.

![Clocks tab](images/cydwr_clocks.png)

### I2C component

An **I2C (SCB mode) v4.0** component named `I2C` was added.

| Parameter | Value |
|:----------|:------|
| Mode | Master |
| Data rate | 100 kbit/s (400 kbit/s in step 10) |
| Actual data rate | 100 kbit/s (381 kbit/s for 400) |
| Oversampling factor | 16 (low 8, high 8), selected automatically |
| Clock from terminal | off (internal clock `I2C_SCBCLK`) |

One SCL period consists of a low and a high phase, each a whole number of SCB clock cycles, so the SCL
frequency is the SCB clock divided by the sum of both oversampling factors:

```
SCB clock = HFCLK / divider = 24 000 000 / 15 = 1 600 000 Hz
f_SCL     = SCB clock / (OVS_low + OVS_high) = 1 600 000 / (8 + 8) = 100 000 Hz
T_SCL     = 10 us
```

The divider is an integer, so the actual rate equals the requested one: the Customizer shows
*Actual data rate = 100 kbps*, the generated constant `I2C_I2C_DATA_RATE_ACTUAL` is 100 and the Clocks
tab shows `I2C_SCBCLK` = 1.6 MHz with divider 15.

![I2C Basic tab, 100 kbps](images/i2c_basic_100.png)

### Log and marker pin

P4[0]/P4[1] are used by I2C, so the hardware UART of lab 2 cannot be used. The log goes through a
**Software Transmit UART v1.50** named `SW_Tx_UART` (115200 bit/s, static pin). It is transmit-only and
bit-banged: one character takes 10 / 115200 = 86.8 us and blocks the CPU, so the log is printed between
I2C transactions, never during them.

![SW_Tx_UART configuration](images/sw_tx_uart.png)

`Pin_Mark` is a software-driven digital output (strong drive, initially low, HW connection off) that is
high for the duration of every transaction, which makes the transaction length measurable on D6.

![Schematic](images/schematic.png)

### Pins

| Signal | Port | Pin | Purpose |
|:-------|:----:|:---:|:--------|
| `\I2C:scl\` | P4[0] | 20 | I2C clock |
| `\I2C:sda\` | P4[1] | 21 | I2C data |
| `\SW_Tx_UART:tx\` | P2[7] | 9 | log → UART of the programmer |
| `Pin_Mark` | P0[2] | 26 | transaction marker for the logic analyzer |

![Pins tab](images/cydwr_pins.png)

### Bus scanner (`task1`)

The program probes every valid 7-bit address 0x08…0x77 (0x00…0x07 and 0x78…0x7F are reserved).
`I2C_I2CMasterSendStart()` generates START and sends the address with the write bit; it returns
`I2C_I2C_MSTR_NO_ERROR` when a device answers with ACK. `I2C_I2CMasterSendStop()` is always called,
even after a NACK, to release the bus. The last argument of both calls is a 5 ms timeout.

Expected log (four devices):

```
Scan 0x08..0x77
  found 0x1C
  found 0x24
  found 0x6A
  found 0x76
```

The build finishes without errors and warnings: Flash 4440 bytes (13.5 %), SRAM 1600 bytes.

![Build output, scanner](images/build_output_scanner.png)

Probing one address is the shortest possible transaction (START, address byte, ACK/NACK clock, STOP):

```
T_NAK  ~ 9 / f_SCL = 90 us            (about 110 us with START and STOP)
T_scan ~ 112 * 110 us + 4 * 14 * 86.8 us = 12.3 ms + 4.9 ms ~ 17.2 ms
```

The `Pin_Mark` pulse also covers the function-call overhead, so it is longer than the bus time.

---

## Task 2 – Transport layer, device IDs and sensor drivers (`task2`)

### Transport layer

Every operation returns an `I2cResult`: `OK`, `NACK` (no device at the address), `BUS` or `TIMEOUT`.
`I2cWaitDone()` polls `I2C_I2CMasterStatus()` every 10 us for at most 5 ms, so the program never hangs
when a sensor does not answer.

| Function | Transaction |
|:---------|:------------|
| `I2cWriteReg()`, `I2cWriteReg8()` | `S Addr+W Reg Data… P` |
| `I2cReadReg()` | `S Addr+W Reg Sr Addr+R Data… P` (or two transactions with STOP when `USE_REPEATED_START` is 0) |
| `I2cProbe()` | `S Addr+W P`, returns 1 on ACK |

### Devices on the bus

| Device | Purpose | Address (7-bit) | ID register / value |
|:-------|:--------|:---------------:|:-------------------:|
| LIS3MDL | magnetometer, temperature | 0x1C | 0x0F / 0x3D |
| PCF8574 (LCD1602) | port expander of the display | 0x24 | none |
| LSM6DS3TR-C | accelerometer, gyroscope, temperature | 0x6A | 0x0F / 0x6A |
| BMP280 | pressure, temperature | 0x76 | 0xD0 / 0x58 |

Expected log after reset:

```
=== Lab_3 I2C ===
Scan 0x08..0x77
  0x1C LIS3MDL
  0x24 PCF8574 (LCD1602)
  0x6A LSM6DS3TR-C
  0x76 BMP280
Found: 4
LSM WHO_AM_I: 6A OK
LIS WHO_AM_I: 3D OK
BMP ID: 58 OK
```

followed every 500 ms by one line per sensor (`LSM  acc[mg] … gyr[mdps] … T[C] …`,
`LIS  mag[mG] … T[C] …`, `BMP  T[C] … raw P …`).

### Reading WHO_AM_I

`S 0x6A W ACK 0x0F ACK Sr 0x6A R ACK 0x6A NAK P` – three bytes on the bus:

```
T_WHO = (9 * 3 + 2) / f_SCL = 290 us
```

* **Why the last byte ends with NAK.** During a read the master is the receiver and generates the
  acknowledge bit. ACK would mean "send the next byte" and the sensor would keep driving SDA. With NAK
  the sensor releases SDA and the master can generate STOP. It is not an error.
* **Parts of the transaction.** Write part (START, address + W, register address 0x0F), repeated START
  without STOP (the bus is not released, nobody can interfere), read part (address + R, data byte,
  NAK from the master, STOP).
* **`USE_REPEATED_START = 0`.** The transfer splits into two transactions of two bytes each,
  `S 0x6A W 0x0F P` and `S 0x6A R 0x6A NAK P`: 40 SCL clocks = 400 us plus the software gap between
  them, instead of 290 us.

### Sensor initialization

| Sensor | Register | Value | Meaning |
|:-------|:---------|:-----:|:--------|
| LSM6DS3TR-C | CTRL3_C (0x12) | 0x01 | software reset, wait until bit 0 is cleared |
| LSM6DS3TR-C | CTRL3_C (0x12) | 0x44 | BDU = 1, IF_INC = 1 (address auto-increment) |
| LSM6DS3TR-C | CTRL1_XL (0x10) | 0x40 | accelerometer 104 Hz, ±2 g |
| LSM6DS3TR-C | CTRL2_G (0x11) | 0x40 | gyroscope 104 Hz, 250 dps |
| LIS3MDL | CTRL_REG2 (0x21) | 0x04 | soft reset, 10 ms pause |
| LIS3MDL | CTRL_REG1 (0x20) | 0xF0 | temperature sensor on, ultra-high performance XY, 10 Hz |
| LIS3MDL | CTRL_REG2 (0x21) | 0x00 | ±4 gauss |
| LIS3MDL | CTRL_REG3 (0x22) | 0x00 | continuous conversion |
| LIS3MDL | CTRL_REG4 (0x23) | 0x0C | ultra-high performance Z |
| BMP280 | reset (0xE0) | 0xB6 | reset, 10 ms pause, then read dig_T1…dig_T3 (0x88, 6 bytes) |
| BMP280 | ctrl_meas (0xF4) | 0x25 | before every measurement: ×1, ×1, forced mode |

Burst reads: `LsmPrint()` reads 14 bytes from 0x20 (temperature, gyroscope, accelerometer),
`LisPrint()` 8 bytes from `0x28 | 0x80` (the MSB enables auto-increment), `BmpPrint()` 6 bytes from 0xF7
and `BmpInit()` 6 calibration bytes from 0x88. All conversions use integer arithmetic
(`mg = raw * 61 / 1000`, `mdps = raw * 875 / 100`, `mG = raw * 1000 / 6842`).

The three temperatures differ because every sensor measures the temperature of its own die (self-heating,
neighbouring parts). The temperature sensors of the LSM6DS3TR-C and LIS3MDL are auxiliary and count from a
nominal 25 °C without individual calibration, while the BMP280 uses factory calibration coefficients and
is the most accurate of the three.

### Expected timing at 100 kbit/s

A byte with its acknowledge bit takes 9 SCL clocks, so a transaction of N bytes lasts about
`(9 * N + 2) / f_SCL`.

| Parameter | Calculation | Saleae | Difference |
|:----------|:-----------:|:------:|:----------:|
| SCL rate, kbit/s (actual) | 100 | *to be measured* | |
| Address probe with NAK, us | ≈ 90 | *to be measured* | |
| Full scan 0x08…0x77, ms | ≈ 17.2 | *to be measured* | |
| WHO_AM_I read (3 bytes), us | ≈ 290 | *to be measured* | |
| Burst of 14 bytes (LSM), us | ≈ 1550 | *to be measured* | |
| `Pin_Mark` − bus time, us | — | *to be measured* | — |
| BMP280 measurement, ms | ≈ 6 | *to be measured* | |

Bus efficiency: 14 useful bytes out of 17 (82.4 %) in the burst against 1 out of 3 (33.3 %) for a
single-byte read – the three service bytes are constant, so longer bursts cost less per data byte.

### Step 10 experiments

`task2/main.c` has compile-time switches for the experiments:

| Switch | Effect |
|:-------|:-------|
| `USE_REPEATED_START (0u)` | register address and data are sent as two transactions with STOP in between |
| `EXP_LSM_WRONG_ADDR (1u)` | LSM6DS3TR-C is addressed at 0x6B: the log shows `NACK`, the program keeps running |
| `EXP_LCD_BACKLIGHT (1u)` | writes 0x00 / 0x08 to the PCF8574 every 500 ms (two-byte transaction without a register byte, bit 3 drives the backlight) |

**Bus speed.** With the data rate set to 400 kbit/s PSoC Creator selects an 8 MHz SCB clock (divider 3)
and oversampling 13 (low) + 8 (high):

```
f_SCL = 8 000 000 / (13 + 8) = 380 952 Hz ~ 381 kbit/s,  T_SCL = 2.62 us
```

The actual rate is 4.8 % below the requested one, and the low phase is longer than the high phase to meet
the Fast-mode minimum low time. Transactions are expected to become 3.81 times shorter, not 4.

![I2C Basic tab, 400 kbps](images/i2c_basic_400.png)

| Parameter | Calculation, 100 | Calculation, 381 | Saleae, 100 | Saleae, 400 |
|:----------|:----------------:|:----------------:|:-----------:|:-----------:|
| SCL period, us | 10.00 | 2.62 | *to be measured* | *to be measured* |
| WHO_AM_I read, us | 290 | 76 | *to be measured* | *to be measured* |
| Burst of 14 bytes, us | 1550 | 407 | *to be measured* | *to be measured* |

---

## Task 3 – Variant 5: real rate of new accelerometer data (`task3`)

**Settings.** I2C 100 kbit/s (actual 100). `CTRL1_XL (0x10) = 0x20`: ODR_XL = 0010 → 26 Hz, ±2 g.

**Algorithm.** `VariantTask()` replaces the three print functions in the main loop and calls
`MeasureOdr()`, which writes `CTRL1_XL`, waits 300 ms and then polls `STATUS_REG (0x1E)` 1000 times with
`CyDelay(1)` between polls. When bit 0 (XLDA) is set, six acceleration bytes are read in one burst from
0x28 (this clears the flag) and the counter of new samples N is incremented, so every sample is counted
exactly once. To repeat the measurement for the other rates without reprogramming, `VariantTask()` cycles
through 26 Hz (0x20), 104 Hz (0x40) and 12.5 Hz (0x10). The log line is printed after the polling loop
because the software UART blocks the CPU. All I2C errors go through `I2cResult`: a failed `CTRL1_XL`
write skips the measurement with a message, errors during polling are counted and printed.

Log format:

```
ODR 26 Hz (CTRL1_XL=0x20): polls 1000, new samples N, acc[mg] X Y Z
```

**Calculation.**

```
T_status = (9 * 3 + 2) / 100 000       = 290 us
T_burst6 = (9 * (3 + 6) + 2) / 100 000 = 830 us
```

One poll takes at least 1 ms + 0.29 ms = 1.29 ms and every new sample adds 0.83 ms. Since N = ODR · T:

```
T = 1000 * 1.29 ms + N * 0.83 ms  →  T = 1.29 / (1 − ODR * 0.00083) s
```

The real rate is `ODR = N / T`, where N comes from the log and T is measured with the logic analyzer from
the first to the last `Pin_Mark` pulse of the polling loop. The number of burst reads in the capture must
equal N.

| ODR, Hz | CTRL1_XL | N, calc. | T, calc., s | N, log | T, Saleae, s | ODR measured, Hz | Deviation, % |
|:-------:|:--------:|:--------:|:-----------:|:------:|:------------:|:----------------:|:------------:|
| 26 | 0x20 | 34 | 1.318 | *to be measured* | | | |
| 104 | 0x40 | 147 | 1.412 | *to be measured* | | | |
| 12.5 | 0x10 | 16 | 1.304 | *to be measured* | | | |

The calculated T is a lower bound (software overhead is not included). The polling rate of about 775 Hz is
far above all three ODR values, so no sample is missed. The resolution of the method is one sample per T,
i.e. about ±0.76 Hz: ±2.9 % at 26 Hz, ±0.7 % at 104 Hz and ±6 % at 12.5 Hz.

The build finishes without errors and warnings: Flash 8616 bytes (26.3 %), SRAM 1632 bytes.

![Build output, variant 5](images/build_output_variant5.png)

---

## Summary

| Parameter | Calculation | IDE actual | Measured (Saleae) |
|:----------|:-----------:|:----------:|:-----------------:|
| SCB clock (100 kbit/s), MHz | 1.6 | 1.6 (divider 15) | — |
| SCL rate (100 kbit/s), kbit/s | 100 | 100 | *to be measured* |
| SCL rate (400 kbit/s), kbit/s | 381 | 381 | *to be measured* |
| WHO_AM_I read, us | 290 | — | *to be measured* |
| Burst of 14 bytes (LSM), us | 1550 | — | *to be measured* |
| Burst of 6 bytes (variant), us | 830 | — | *to be measured* |
| ODR 26 / 104 / 12.5 Hz | 26 / 104 / 12.5 | — | *to be measured* |

## Conclusions

The SCB block of the PSoC 4 was configured as an I2C master and its clocking was calculated: with
IMO = 24 MHz the 100 kbit/s rate is generated exactly (SCB clock 1.6 MHz, oversampling 16), while the
400 kbit/s setting gives 381 kbit/s. A bus scanner, a transport layer with error handling, ID checks and
drivers for the LSM6DS3TR-C, LIS3MDL and BMP280 were implemented, and the expected transaction times were
calculated. For variant 5 a function that measures the real rate of new accelerometer data through the
XLDA flag was written for ODR 26, 104 and 12.5 Hz. All projects build without errors; the measurements on
the board with the Saleae Logic analyzer are still to be done.
