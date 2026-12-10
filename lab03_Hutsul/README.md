# Lab 3 – I2C master (SCB) in PSoC 4: bus scanner and digital sensors

**Student:** Denys Hutsul, 4th year, Computer Engineering  
**Variant:** 5 (I2C 100 kbit/s, LSM6DS3, real rate of new accelerometer data, ODR 26 Hz)  
**Board:** Smart_safe (PSoC 4, CY8C4245AXI-483) with LSM6DS3, LIS3MDL, BMP280 and an LCD1602 behind a PCF8574  
**IDE:** PSoC Creator 4.4, Saleae Logic 2

**Full report (PDF, Ukrainian):** [Lab3_Hutsul_report.pdf](Lab3_Hutsul_report.pdf)

> The task text names the accelerometer LSM6DS3TR-C (WHO_AM_I = 0x6A). The board actually carries an
> **LSM6DS3 (WHO_AM_I = 0x69)**. Registers, ODR codes, the XLDA flag and the accelerometer/gyroscope
> sensitivities are the same, so only the expected ID in the code was changed to 0x69.

## Goal

Learn how the I2C bus works and how to configure the SCB block as an I2C master in PSoC Creator 4.4,
scan the bus, read and write the registers of digital sensors, and use the Saleae Logic analyzer to
decode the transactions and measure their timing.

## Variant data

| Part of the work | IMO | I2C data rate | Devices | Topic |
|:-----------------|:---:|:-------------:|:--------|:------|
| Base part | 24 MHz | 100 kbit/s | LSM6DS3, LIS3MDL, BMP280, PCF8574 | scanner, device IDs, sensor drivers |
| Experiments | 24 MHz | 100 / 400 kbit/s | the same | bus speed, wrong address, write without a register, repeated start |
| Variant 5 | 24 MHz | 100 kbit/s | LSM6DS3 | ODR 26 Hz: real rate of new data |

## Repository layout

```
lab03_Hutsul/
├── task1/            I2C bus scanner
├── task2/            transport layer with error handling, bus scanner, device IDs,
│                     drivers of the three sensors and switches for the experiments
├── task3/            variant 5: real output data rate of the accelerometer
│   ├── lab3.cywrk
│   ├── lab3.cydsn/   lab3.cyprj, lab3.cydwr, TopDesign/TopDesign.cysch, main.c
│   └── Session 0.sal Saleae Logic 2 capture of the variant 5 program (24 MS/s, 32.6 s)
├── images/           screenshots used in this README
├── Lab3_Hutsul_report.pdf   full lab report submitted to the teacher (Ukrainian)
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
   `task3/Session 0.sal` opens directly in Logic 2.

---

## Task 1 – Project, components and the bus scanner

### Components

| Component | Settings |
|:----------|:---------|
| `I2C` (SCB mode v4.0) | Master, 100 kbit/s, internal clock, oversampling 16 (low 8, high 8) → actual 100 kbit/s |
| `SW_Tx_UART` v1.50 | 115200 bit/s, static pin P2[7]; the log is printed between I2C transactions |
| `Pin_Mark` | digital output, strong drive, initially low, HW connection off; high for the duration of every transaction |

```
SCB clock = HFCLK / divider = 24 000 000 / 15 = 1 600 000 Hz
f_SCL     = SCB clock / (OVS_low + OVS_high) = 1 600 000 / (8 + 8) = 100 000 Hz
```

![Schematic](images/schematic.png)

![I2C Basic tab, 100 kbps](images/i2c_basic_100.png)

| Signal | Port | Purpose |
|:-------|:----:|:--------|
| `\I2C:scl\` | P4[0] | I2C clock |
| `\I2C:sda\` | P4[1] | I2C data |
| `\SW_Tx_UART:tx\` | P2[7] | log → UART of the programmer |
| `Pin_Mark` | P0[2] | transaction marker for the logic analyzer |

![Pins tab](images/cydwr_pins.png)

### Bus scanner (`task1`)

The program probes every valid 7-bit address 0x08…0x77 with `I2C_I2CMasterSendStart()` (address + W)
and prints the address when the device answers ACK; `I2C_I2CMasterSendStop()` is always called to release
the bus. Four devices answer: **0x1C** (LIS3MDL), **0x24** (PCF8574 of the LCD), **0x6A** (LSM6DS3),
**0x76** (BMP280); all other addresses get NAK.

### Scan in Saleae Logic

| SCL frequency | One address probe with NAK | Full scan 0x08…0x77 |
|:-------------:|:--------------------------:|:-------------------:|
| 10 periods = 100 us → **100 kHz** | **137.75 us** on the bus (`Pin_Mark` 139.17 us) | **21.11 ms** |

![SCL period, 100 kbit/s](images/scl_period_100.png)

![Address probe with NAK](images/scan_nak_probe.png)

![Full scan](images/scan_full.png)

---

## Task 2 – Transport layer, device IDs and sensor drivers (`task2`)

### Transport layer

Every operation returns an `I2cResult`: `OK`, `NACK`, `BUS` or `TIMEOUT`. `I2cWaitDone()` polls
`I2C_I2CMasterStatus()` for at most 5 ms, so the program never hangs when a sensor does not answer.

| Function | Transaction |
|:---------|:------------|
| `I2cWriteReg()`, `I2cWriteReg8()` | `S Addr+W Reg Data… P` |
| `I2cReadReg()` | `S Addr+W Reg Sr Addr+R Data… P` (two transactions with STOP when `USE_REPEATED_START` is 0) |
| `I2cProbe()` | `S Addr+W P`, returns 1 on ACK |

![Scanner output](images/scan_terminal.png)

### Device IDs

| Device | Address | ID register | Expected / read |
|:-------|:-------:|:-----------:|:---------------:|
| LIS3MDL | 0x1C | 0x0F | 0x3D / 0x3D |
| LSM6DS3 | 0x6A | 0x0F | 0x69 / 0x69 |
| BMP280 | 0x76 | 0xD0 | 0x58 / 0x58 |

![Device IDs](images/ids_terminal.png)

Reading one register is `S 0x6A+W 0x0F Sr 0x6A+R data NAK P`: the master first writes the register
number (0x0F = WHO_AM_I), then reads its content after a repeated START. The last byte gets NAK because
the master, as the receiver, tells the sensor that no more bytes are needed and then generates STOP.
With `USE_REPEATED_START = 0` the read splits into two transactions with STOP in between.

![WHO_AM_I with repeated START](images/who_am_i_rs1.png)

![WHO_AM_I without repeated START](images/who_am_i_rs0.png)

### Sensor drivers

`LsmPrint()` reads 14 bytes from 0x20 (temperature, gyroscope, accelerometer), `LisPrint()` 8 bytes
from `0x28 | 0x80` (MSB = auto-increment), `BmpPrint()` 6 bytes from 0xF7, `BmpInit()` 6 calibration
bytes from 0x88. The board lies flat, so the accelerometer shows about 1000 mg on Z.

![Sensor output](images/sensors_terminal.png)

The three temperatures differ: every sensor measures its own die. The BMP280 is factory-calibrated and
the most accurate. The LIS3MDL temperature sensor is relative only (no absolute zero), and the formula
from the task (256 LSB/°C) is for the LSM6DS3TR-C, while the LSM6DS3 has 16 LSB/°C.

### Timing at 100 kbit/s

A byte with its acknowledge bit takes 9 SCL clocks, so a transaction of N bytes lasts about
`(9 * N + 2) / f_SCL`. Burst of 14 bytes: 3 service bytes + 14 data bytes = 17 bytes → 1550 us.

![SCL duty cycle](images/scl_duty_100.png)

![Burst of 14 bytes, bus](images/burst14_bus_100.png)

![Burst of 14 bytes, Pin_Mark](images/burst14_pinmark_100.png)

![BMP280: ctrl_meas write and status poll](images/bmp_status_poll.png)

| Parameter | Calculation | Saleae | Difference |
|:----------|:-----------:|:------:|:----------:|
| SCL rate, kbit/s (actual) | 100 | 100 (duty 50 %) | 0 |
| Address probe with NAK, us | 90 | 137.75 | +47.75 |
| Full scan 0x08…0x77, ms | 17.2 | 21.11 | +3.9 |
| Single register read (4 bytes), us | 380 | 458 | +78 |
| Burst of 14 bytes (LSM), us | 1550 | 1645.5 | +95.5 |
| `Pin_Mark` − bus time, us | — | 39.4 | — |
| BMP280 `ctrl_meas` write → first `status` poll, ms | ≈ 1.3 | 1.539 (status 0x0C, still measuring) | +0.24 |

Measured times are longer than the calculation because of short gaps between bytes while the driver
prepares the next one. `Pin_Mark` also covers the software overhead of the driver. Bus efficiency:
14 / 17 = 82.4 % for the burst against 1 / 4 = 25 % for a single register read.

### Experiments

`task2/main.c` has compile-time switches:

| Switch | Effect |
|:-------|:-------|
| `USE_REPEATED_START (0u)` | register address and data are sent as two transactions with STOP in between |
| `EXP_LSM_WRONG_ADDR (1u)` | the accelerometer is addressed at 0x6B: the log shows `NACK`, the program keeps running |
| `EXP_LCD_BACKLIGHT (1u)` | writes 0x00 / 0x08 to the PCF8574 every 500 ms (bit 3 drives the backlight) |

**400 kbit/s.** PSoC Creator selects an 8 MHz SCB clock and oversampling 13 + 8, so the actual rate is
8 000 000 / 21 = **381 kbit/s**. Measured SCL period 2.67 us (375 kHz); the burst of 14 bytes takes
**492.3 us** instead of 1645.5 us (3.34 times shorter).

![I2C Basic tab, 400 kbps](images/i2c_basic_400.png)

![SCL period, 400 kbit/s](images/scl_period_400.png)

![Burst of 14 bytes, 400 kbit/s](images/burst14_bus_400.png)

**Wrong address.** At 0x6B nobody answers: the master gets NAK on the address byte and generates STOP
at once; the error is detected in about 140 us.

![Wrong address](images/wrong_address.png)

**Write without a register.** The PCF8574 has no registers: the transaction is the address and one data
byte. Writing 0x00 and 0x08 with a 500 ms pause makes the LCD backlight blink.

![LCD backlight write](images/lcd_backlight_write.png)

![Pause between writes](images/lcd_backlight_pause.png)

**Repeated START.** With `USE_REPEATED_START = 1` the register write and the read are one transaction
(Sr between them); with 0 there is a STOP after the register byte and a new START before the read.

![Burst read with repeated START](images/burst_rs1.png)

![Burst read without repeated START](images/burst_rs0.png)

---

## Task 3 – Variant 5: real rate of new accelerometer data (`task3`)

**Settings.** I2C 100 kbit/s (actual 100). `CTRL1_XL (0x10) = 0x20`: ODR_XL = 0010 → 26 Hz, ±2 g.

**Algorithm.** `MeasureOdr()` writes `CTRL1_XL`, waits 300 ms and then polls `STATUS_REG (0x1E)`
1000 times with `CyDelay(1)` between polls. When bit 0 (XLDA) is set, six acceleration bytes are read in
one burst from 0x28 (this clears the flag) and the counter N is incremented. `VariantTask()` cycles through
26 Hz (0x20), 104 Hz (0x40) and 12.5 Hz (0x10). The log line is printed after the polling loop because the
software UART blocks the CPU.

**Calculation.** A status read is 4 bytes (380 us), a burst of 6 bytes is 9 bytes (830 us):

```
T = 1000 * (1 ms + 0.38 ms) + N * 0.83 ms,  N = ODR * T  →  T = 1.38 / (1 − ODR * 0.00083) s
```

The real rate is `N / T`, where N comes from the log and T is measured in Saleae from the first rising
edge to the last falling edge of `Pin_Mark` in the polling loop. A more exact estimate uses the intervals
between burst reads (from the 2nd to the last burst), because the first poll already finds a sample that
was produced during the 300 ms pause.

![Variant log](images/variant_log.png)

![Cycle, ODR 26 Hz](images/variant_cycle_26hz.png)

![Cycle, ODR 104 Hz](images/variant_cycle_104hz.png)

![Cycle, ODR 12.5 Hz](images/variant_cycle_12hz.png)

![STATUS_REG read and burst of 6 bytes](images/variant_status_burst.png)

![Poll period](images/variant_poll_period.png)

| ODR, Hz | CTRL1_XL | N, calc. | T, calc., s | N, log | T, Saleae, s | N / T, Hz | By intervals, Hz | Deviation, % |
|:-------:|:--------:|:--------:|:-----------:|:------:|:------------:|:---------:|:----------------:|:------------:|
| 26 | 0x20 | 37 | 1.410 | 41 | 1.5449 | 26.54 | 25.99 | −0.04 |
| 104 | 0x40 | 157 | 1.510 | 175 | 1.6771 | 104.35 | 103.96 | −0.04 |
| 12.5 | 0x10 | 17 | 1.395 | 21 | 1.5248 | 13.77 | 12.99 | +3.9 |

The log values repeat identically over 8 cycles. T is longer than calculated because the real
transactions are longer: poll period 1.505 ms, status read 458 us (bus) / 501 us (`Pin_Mark`),
burst of 6 bytes 938.7 us / 985 us. With these measured values the model
`T = 1.505 / (1 − ODR * 0.00097)` matches the capture within 0.2 %. The accelerometer produces data at
26 and 104 Hz within 0.04 %; the "12.5 Hz" mode actually runs at 13 Hz (26 / 2).

---

## Conclusions

The SCB block of the PSoC 4 was configured as an I2C master: 100 kbit/s is generated exactly, while the
400 kbit/s setting gives 381 kbit/s. A bus scanner, a transport layer with error handling, ID checks and
drivers for the LSM6DS3, LIS3MDL and BMP280 were implemented and checked on the board and in Saleae Logic;
the measured transactions are longer than the calculation (by 6 % for the 14-byte burst) because of gaps between bytes and START/STOP timing. For
variant 5 the real accelerometer data rate was measured: 25.99 Hz for 26 Hz, 103.96 Hz for 104 Hz and
12.99 Hz for the 12.5 Hz setting.
