# ND01 — สรุปการเรียนรู้ Week 01–05

![course](https://img.shields.io/badge/course-KMUTT%20ND69-1a2f5a?style=flat-square)
![track](https://img.shields.io/badge/track-ND01-0e7490?style=flat-square)
![board](https://img.shields.io/badge/board-ESP32--S3-red?style=flat-square)
![idf](https://img.shields.io/badge/ESP--IDF-v6.1-brightgreen?style=flat-square)
![rtos](https://img.shields.io/badge/RTOS-FreeRTOS-orange?style=flat-square)

> Mini-Project #1 (Week 06): สรุปเนื้อหาและสิ่งที่ลงมือทำในกลุ่ม ND01 (Embedded Systems) ตั้งแต่ Week 01 ถึง Week 05

## สารบัญ

- [ภาพรวม](#ภาพรวม)
- [Week 01 — Introduction](#week-01--introduction)
- [Week 02 — ฮาร์ดแวร์บอร์ด ES3C28P](#week-02--ฮาร์ดแวร์บอร์ด-es3c28p)
- [Week 03 — ติดตั้ง ESP-IDF และ Hello World](#week-03--ติดตั้ง-esp-idf-และ-hello-world)
- [Week 04 — Onsite #1: Workshop firmware + FreeRTOS](#week-04--onsite-1-workshop-firmware--freertos)
- [Week 05 — Self-learning](#week-05--self-learning)
- [ตัวเลขที่ควรคำนวณเป็น](#ตัวเลขที่ควรคำนวณเป็น)
- [บทเรียนสำคัญ](#บทเรียนสำคัญ)
- [แหล่งอ้างอิง](#แหล่งอ้างอิง)

---

## ภาพรวม

| Week | หัวข้อ | สิ่งที่ได้ |
|---|---|---|
| 01 | Introduction | ภาพรวมกลุ่ม ND01 — electronics / embedded systems |
| 02 | ฮาร์ดแวร์บอร์ด ES3C28P (15 บท) | ชิป → หน่วยความจำ → อุปกรณ์บนบอร์ด → toolchain → Embedded C / FreeRTOS |
| 03 | ติดตั้ง ESP-IDF v6.1 | environment ที่ build / flash / monitor ได้จริง + Hello World |
| 04 | Onsite #1 | ตั้งค่า workshop repo บนบอร์ด Waveshare ESP32-S3 + FreeRTOS (tick, priority) |
| 05 | Self-learning | ทดลอง workshop ซ้ำด้วยตัวเองบนบอร์ด Waveshare ESP32-S3 |

ผมมองบอร์ดนี้เป็น **ระบบ HMI ขนาดเล็ก**: ซีพียู 2 คอร์ทำงาน application ส่วนงานที่ต้องตรงเวลา (จอ, touch, เสียง, LED, SD card) ส่งให้ peripheral เฉพาะทางทำ แล้วใช้ FreeRTOS แบ่งงานเป็น task ที่ส่งข้อมูลถึงกันผ่าน queue หรือ notify

---

## Week 01 — Introduction

แนะนำกลุ่ม ND01 ขอบเขตของ track embedded และเครื่องมือที่ใช้ตลอดคอร์ส ได้แก่ บอร์ด ES3C28P, ESP-IDF, FreeRTOS, Git/GitHub

---

## Week 02 — ฮาร์ดแวร์บอร์ด ES3C28P

### ชิป ESP32-S3R8

- **Board ≠ Chip ≠ Module:** ES3C28P คือบอร์ดทั้งแผ่น ส่วน ESP32-S3R8 คือแพ็กเกจชิปที่มี PSRAM 8 MB อยู่ในแพ็กเกจเดียวกัน (แต่ไม่ได้อยู่บน die เดียวกับ CPU) ถึงความจุจะเท่ากับ module อย่าง WROOM-N16R8 ก็ใช้แทนกันไม่ได้
- CPU Xtensa LX7 2 คอร์ สูงสุด 240 MHz, Wi-Fi 2.4 GHz + Bluetooth LE 5 (ไม่มี Bluetooth Classic), native USB
- สาย ESP: ESP8266 (Wi-Fi) → ESP32 (Wi-Fi + BT) → ESP32-S3 (USB, BLE 5, vector instructions) เวลาเลือกชิปต้องดูความสามารถที่งานต้องใช้ ไม่ใช่ดูว่าเลขรุ่นใหม่กว่า

### หน่วยความจำ

| ชนิด | ขนาด | ไฟดับแล้วข้อมูลอยู่ไหม | ใช้ทำอะไร |
|---|---|---|---|
| Internal SRAM | 512 KB | ไม่อยู่ | stack, ข้อมูลสำคัญ, DMA buffer |
| RTC SRAM | 16 KB | อยู่เฉพาะตอน deep sleep | ค่าที่ต้องเก็บข้าม sleep (`RTC_DATA_ATTR`) |
| PSRAM (octal) | 8 MB | ไม่อยู่ | framebuffer, buffer ขนาดใหญ่ |
| Flash (QSPI ภายนอก) | 16 MB | อยู่ | firmware, NVS, ไฟล์ asset |
| ROM | 384 KB | อยู่ | boot ขั้นแรก, recovery |
| eFuse | เล็กมาก | อยู่ถาวร (เขียนได้ครั้งเดียว) | ID, calibration, security config |

```mermaid
flowchart LR
    CPU --> C[cache / MMU]
    C --> S[SRAM<br/>direct]
    C --> F[Flash<br/>XIP via cache]
    C --> P[PSRAM<br/>via cache]
```

- **XIP:** โค้ดส่วนใหญ่รันจาก flash ผ่าน cache ช่วงที่เขียน flash แล้ว cache ถูกปิด ISR ที่ยังต้องทำงานต้องอยู่ใน IRAM **ทั้งเส้นทางการเรียก** ใส่ `IRAM_ATTR` แค่ที่ฟังก์ชันแรกไม่พอ
- **จองหน่วยความจำตามคุณสมบัติที่ต้องการ:** ใช้ `heap_caps_malloc(size, MALLOC_CAP_INTERNAL | MALLOC_CAP_DMA)` เมื่อ buffer ต้องอยู่ใน internal RAM และใช้กับ DMA ได้
- **Partition:** bootloader `0x0000` → partition table `0x8000` → app `0x10000` ถ้าจะทำ OTA ต้องมี 2 slot + otadata
- **NVS:** key-value store สำหรับค่าเล็ก ๆ เช่น Wi-Fi credentials ไม่ควร commit ทุกรอบ loop เพราะ flash มีอายุการเขียนจำกัด
- **วัดค่าที่ทำให้ระบบพังได้จริง:** free internal heap, minimum free heap, largest free block, stack high-water mark

ลำดับการ boot: **ROM → bootloader → app**

### อุปกรณ์บนบอร์ดและขา GPIO

| อุปกรณ์ | Bus | GPIO | สิ่งที่ต้องระวัง |
|---|---|---|---|
| USB-C (native) | USB Serial/JTAG | 19 (D−), 20 (D+) | ไม่มีชิป USB-UART ชื่อพอร์ตเปลี่ยนได้หลังรีเซ็ต |
| UART0 header | UART | 43 TX, 44 RX | แยก log ออกมาทางนี้ แล้วใช้ USB ส่งข้อมูลอย่างเดียว |
| ไฟ / แบตเตอรี่ | TP4054 + ME6217 LDO | 9 (ADC1_CH8, divider ~1:2) | แรงดันแบตไม่ได้บอก % ตรง ๆ เพราะความสัมพันธ์ไม่เป็นเส้นตรง |
| จอ ILI9341 240×320 | SPI | 12 CLK, 11 MOSI, 13 MISO, 10 CS, 46 DC, 45 BL | ต้องส่งคำสั่ง INVON `0x21`, RGB565 ส่ง high byte ก่อน, จอดำอาจเป็นเพราะ backlight ไม่ติด |
| Touch FT6336G | I2C `0x38` | 16 SDA, 15 SCL, 17 INT, 18 RST | ใช้บัสร่วมกับ codec และต้องแยกกรณีอ่านค่าพลาดออกจากกรณีปล่อยนิ้ว |
| เสียง ES8311 + amp + MEMS mic | I2C `0x18` + I2S | 4 MCLK, 5 BCLK, 7 WS, 8 DOUT, 6 DIN, 1 amp EN | ชื่อ DIN/DOUT ขึ้นกับว่ามองจากฝั่งไหน |
| RGB LED WS2812 | RMT | 42 | ถ้าสร้างสัญญาณด้วย software (bit-bang) LED จะกระพริบเมื่อจอทำงานพร้อมกัน ต้องใช้ RMT |
| microSD | SDMMC 4-bit | 38 CLK, 40 CMD, 39/41/48/47 D0–D3 | ไม่มีขา card-detect และไม่ควรเปิด auto-format |
| Expansion | — | 2, 3, 14, 21 | GPIO3 เป็น strapping pin |

**ขาที่ห้ามใช้:** 0 (BOOT), 3/45/46 (strapping), 19–20 (USB), 26–37 (flash/PSRAM) ทุกขาใช้ logic 3.3 V

**กู้บอร์ดเมื่อ flash ไม่ได้:** กด BOOT ค้างไว้ → กดแล้วปล่อย RESET → ปล่อย BOOT → flash ใหม่

### Embedded C + FreeRTOS

- `volatile` ไม่ใช่เครื่องมือ synchronization ระหว่าง task ให้ใช้ queue / notification / mutex และจาก ISR ให้ใช้ API ที่ลงท้าย `...FromISR`
- ISR ต้องสั้น: รับเหตุการณ์ → ส่งสัญญาณให้ worker task → จบ ห้ามรอ (block) และห้าม malloc
- buffer ที่ส่งให้ driver แบบ async ต้องยังอยู่จนกว่าการส่งจะเสร็จ buffer ที่อยู่บน stack อันตรายที่สุด
- ใน ESP-IDF ขนาด stack ของ task ระบุเป็น **byte** (FreeRTOS ต้นฉบับระบุเป็น word)

| กลไก | ใช้เมื่อ |
|---|---|
| Queue | ส่งข้อมูลพร้อมโอนความเป็นเจ้าของ |
| Task notification | ปลุกหรือนับเหตุการณ์ให้ task เดียว |
| Binary semaphore | ส่งสัญญาณเหตุการณ์ที่ไม่มีข้อมูลแนบ |
| Mutex | ป้องกันทรัพยากรที่หลาย task ใช้ร่วมกัน |
| Event group | รอหลายเงื่อนไขพร้อมกัน |

---

## Week 03 — ติดตั้ง ESP-IDF และ Hello World

```mermaid
flowchart LR
    A[Git + Python] --> B[ESP-IDF v6.1]
    B --> C[ESP32-S3 tools]
    C --> D["idf.py --version"]
    D --> E[build]
    E --> F[flash + monitor]
```

- บน Windows ต้องใช้ **PowerShell** ห้ามใช้ Git Bash (toolchain ไม่รองรับ MSYS/MinGW)
- แยก **parent directory** ออกจาก **`IDF_PATH`** ตัวจริง บนเครื่องผมคือ `C:\esp\v6.1\esp-idf`
- เลือกใช้วิธีเดียวก่อน: terminal **หรือ** ปุ่ม Build ใน VS Code อย่าใช้สลับกันจนกว่าทั้งสองจะทำงานได้

```powershell
idf.py --version
idf.py set-target esp32s3     # ครั้งแรกครั้งเดียว
idf.py build
idf.py -p COMx flash monitor  # ออกจาก monitor: Ctrl+]
```

Hello World พิมพ์ข้อมูลชิป (จำนวนคอร์, Wi-Fi/BLE, revision, ขนาด flash, minimum free heap) แล้วนับถอยหลัง 10 วินาทีก่อน `esp_restart()` ใช้ยืนยันว่า `app_main()` และ `vTaskDelay()` ทำงาน

**ข้อสรุป:** build ผ่าน ≠ flash ผ่าน ≠ ฮาร์ดแวร์ทำงาน ต้องตรวจทีละขั้น

---

## Week 04 — Onsite #1: Workshop firmware + FreeRTOS

> **ผลการเรียน Onsite:** ทำตามได้ครบทุก workshop บนบอร์ด **Waveshare ESP32-S3-Touch-LCD-2.8** (`ws28p`) ที่เลือกใช้ เพราะลงเรียนทั้ง ND1, ND2 และ ND3 จึงใช้บอร์ดตัวเดียวได้ทุกหลักสูตร (workshop repo ชุดนี้ใช้ร่วมกับ ND03 ด้วย)

### ช่วงเช้า — เตรียม environment และ workshop repo

**1) ติดตั้ง ESP-IDF extension ใน VS Code**

![ESP-IDF extension ใน VS Code](images/w04-01-vscode-esp-idf-extension.png)

**2) ยืนยันว่า ESP-IDF ทำงานแล้ว** เมนู ESP-IDF Explorer ขึ้นครบ และ `idf.currentSetup` ชี้ไปที่ `C:\esp\v6.1\esp-idf`

![ESP-IDF Explorer และ settings.json](images/w04-02-esp-idf-explorer.png)

**3) เปิด workshop repo** [`firmware-esp32-s3-workshop`](https://github.com/drsanti/firmware-esp32-s3-workshop) ซึ่งแบ่งโค้ดเป็นสองส่วน: app ที่บาง ๆ ของนักศึกษา (`main.c` / `exNN.c`) กับ library สำเร็จรูป `librobotos_fw.a` ส่วน header อยู่ที่ `include/firmware-esp32-s3-dev/` เช่น `rb.h`, `bsp.h`, `middleware/rb_*.h`

![โครงสร้าง include ของ workshop repo](images/w04-03-workshop-include.png)

![header ใน middleware](images/w04-04-middleware-headers.png)

**4) หาพอร์ตของบอร์ด** บน Windows บอร์ดขึ้นเป็น `USB Serial Device (COMx)` ใน Device Manager (เครื่องผมได้ COM10)

![พอร์ต COM ใน Device Manager](images/w04-05-com-port.png)

**5) ตั้งค่าตาม CLASSROOM-SETUP** แล้ว build lab แรก โปรเจกต์ต้องมีไฟล์ `sdkconfig` ที่ root

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
cd labs\rtos-labs                          # หรือ device-labs / special-labs
.\rb doctor                                # หาพอร์ต + ตรวจ python env
.\rb config --port COM10 --board ws28p     # ตั้งค่าครั้งเดียว
.\rb shell
idf.py set-target esp32s3
exit
.\run 00                                   # เลือก lab + build + flash
```

![CLASSROOM-SETUP และไฟล์ sdkconfig](images/w04-06-classroom-setup.png)

### ช่วงบ่าย — FreeRTOS (rtos-labs)

**เลือก lab ใน `main.c`:** `app_main()` เรียก `bsp_init()` แล้วเรียก `exNN_start()` ของ lab ที่ต้องการ (`.\run NN` แก้ส่วนนี้ให้อัตโนมัติ)

![app_main ใน main.c](images/w04-07-app-main.png)

**ex02 — OS Tick:** tick interrupt เกิดเป็นคาบ (คาบ = 1 / `configTICK_RATE_HZ`) งานใน tick hook ต้องสั้น ห้ามวาดจอ ห้าม `vTaskDelay()` เพราะเวลาที่ใช้ใน interrupt คือเวลาที่ task ใช้ไม่ได้ บนบอร์ดเทียบโหมด LITE กับ BUSY แล้วเห็นว่า UI frame ช้าลงเมื่อ hook ทำงานหนัก

![ex02 OS Tick](images/w04-08-ex02-os-tick.png)

**ex04 — Task priority:** สร้าง task ด้วย `xTaskCreatePinnedToCore()` แล้วกำหนด priority เป็นตัวเลข **ตัวเลขยิ่งสูง task ยิ่งสำคัญ** (ui = 3, phase = 7, hi = 6, mid = 5, lo = 4) แล้วดูว่า task ไหนได้รัน

![ex04 task priority](images/w04-09-task-priority.png)

แนวคิดที่ได้จากช่วงบ่ายคือ ออกแบบ firmware โดยคิดจาก **การแสดงผลบนจอ** และ **การใช้พลังงาน** เป็นตัวตั้ง

**ภาพรวมของ lab ในชุด workshop:** แนวทางคือ "สร้างอุปกรณ์ → เจอปัญหาจริง → ใช้เครื่องมือ FreeRTOS แก้"

| ชุด lab | เนื้อหา |
|---|---|
| `rtos-labs` (ex00–ex15) | task creation, affinity, OS tick, IMU pipeline, priority, suspend, mutex, counting semaphore, event group, reload timer, boot ISR + เกม capstone |
| `device-labs` (ex00–ex06) | Hello Device, Spirit Level, Motion Alarm, Reaction Game, Metronome, Vibration Scope, Task Monitor |
| `special-labs` (ex01–ex06) | mutex, ISR notify, priority/starvation, counting semaphore, event group, auto-reload timer |

**สิ่งที่ได้เรียนรู้**

- callback และ ISR ต้องจบเร็ว งานที่ต้องรอ (เสียง, I/O, วาดจอ) ให้ย้ายไป task แล้วปลุกด้วย notify
- priority สูงกว่าได้ CPU ก่อน ถ้า task priority สูงไม่ยอม block จะทำให้ task ที่ต่ำกว่าไม่ได้รัน (starvation)
- `vTaskDelay` หน่วงเวลาโดยนับจากตอนที่เรียก ส่วน `vTaskDelayUntil` หน่วงจนครบคาบ งานที่ต้องตรงจังหวะให้ใช้ `vTaskDelayUntil`
- เมื่ออัตราผลิตข้อมูลไม่เท่ากับอัตราแสดงผล ให้ใช้ queue เป็นตัวพัก และต้องรู้ให้ได้ว่าเมื่อไร queue เต็ม

---

## Week 05 — Self-learning

สัปดาห์นี้ผมนำ workshop จาก Week 04 มาทดลองซ้ำด้วยตัวเองบนบอร์ด **Waveshare ESP32-S3-Touch-LCD-2.8** (`ws28p`) ที่เลือกไว้ เพื่อยืนยันว่า environment, การ build / flash และ lab ต่าง ๆ ทำงานบนบอร์ดของตัวเองได้จริง ไม่ใช่แค่ทำตามในห้องเรียน

ขั้นตอนที่ใช้ทดลอง:

1. activate ESP-IDF v6.1 ใน PowerShell (`C:\esp\v6.1\esp-idf`)
2. `.\rb doctor` หาพอร์ต แล้ว `.\rb config --port COMx --board ws28p`
3. เลือก lab ด้วย `.\run NN` แล้วเปิด step ทีละขั้นใน `exNN.c` เพื่อดูว่าแต่ละขั้นแก้ปัญหาอะไร
4. ดูผลบนจอและใน serial monitor (`.\run NN monitor`)

<!-- เติมเพิ่มได้: lab ที่ลองเอง, ผลที่เห็นบนบอร์ด, ปัญหาที่เจอและวิธีแก้ -->

แหล่งที่ใช้ศึกษาต่อ:

- [freertos-pc-workshops](https://github.com/drsanti/freertos-pc-workshops) — ฝึก FreeRTOS API บน PC
- `labs/special-labs` และ `labs/rtos-labs` ใน workshop repo

---

## ตัวเลขที่ควรคำนวณเป็น

| เรื่อง | สูตร | ผล |
|---|---|---|
| Framebuffer RGB565 | 240 × 320 × 2 | 153,600 B (150 KiB) → เก็บใน PSRAM |
| เวลาส่ง 1 เฟรมที่ SPI 40 MHz | 153,600 × 8 / 40 M | ≈ 30.7 ms → ส่งเฉพาะส่วนที่เปลี่ยน (dirty rectangle) |
| I2S MCLK @16 kHz | 16,000 × 256 | 4.096 MHz |
| I2S BCLK (2 slot × 16 bit) | 16,000 × 2 × 16 | 512 kHz |
| WS2812 1 ดวง | 24 bit × 1.25 µs | ≈ 30 µs + latch |
| แบตผ่าน divider 1:2 | V_bat = V_pin × 2 | 4.2 V → ~2.1 V ที่ขา ADC |
| ความร้อนที่ LDO | (Vin − Vout) × I | 0.51 W ที่ 300 mA |
| คาบของ metronome | 60,000 / BPM | 120 BPM = 500 ms |

---

## บทเรียนสำคัญ

1. **build ผ่าน ≠ flash ผ่าน ≠ ฮาร์ดแวร์ทำงาน** ต้องตรวจแยกทีละขั้นและเก็บหลักฐาน (log, ผลบนจอ)
2. **ผลที่สังเกตได้ในเครื่องหนึ่งไม่ใช่กฎที่ใช้ได้ทุกกรณี** ต้องทดสอบซ้ำในสภาพการใช้งานของตัวเอง
3. **ทดสอบตอนทุกอย่างทำงานพร้อมกัน** (จอ + เสียง + Wi-Fi) เพราะปัญหาไฟ บัส และ timing จะปรากฏตอนนั้น
4. **ทุก buffer และทุก interface ต้องมีเจ้าของชัดเจน** และส่งต่อกันผ่าน queue หรือ notify ไม่ใช้ตัวแปรร่วมกัน
5. **เรื่อง security:** eFuse เขียนแล้วย้อนกลับไม่ได้, download mode ใช้กู้บอร์ดได้แต่ก็เป็นช่องทางโจมตี, ข้อมูลใน NVS ไม่ได้เข้ารหัสเอง ต้องเปิด flash/NVS encryption แยก

---

## แหล่งอ้างอิง

- [kmutt-nd69 / nd1 / docs](https://github.com/drsanti/kmutt-nd69/tree/main/nd1/docs) — เอกสาร Week 01–03 และ 06
- [firmware-esp32-s3-workshop](https://github.com/drsanti/firmware-esp32-s3-workshop) — workshop Week 04
- [freertos-pc-workshops](https://github.com/drsanti/freertos-pc-workshops)
- [github-hands-on](https://github.com/drsanti/github-hands-on)
- [ESP-IDF Programming Guide (ESP32-S3)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/)
- [FreeRTOS](https://freertos.org/)
