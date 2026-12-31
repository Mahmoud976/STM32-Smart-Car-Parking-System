<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:4338CA,50:312E81,100:111033&amp;height=200&amp;section=header&amp;text=Smart%20Car%20Parking&amp;fontSize=56&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=38&amp;desc=A%20three-slot%20gate%20controller%20on%20STM32F103C6%2C%20from%20startup%20code%20upwards&amp;descSize=18&amp;descAlignY=61" width="100%" alt="Smart Car Parking System"/>

<a href="https://github.com/Mahmoud976/STM32-Smart-Car-Parking-System">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=22&amp;pause=1100&amp;color=818CF8&amp;center=true&amp;vCenter=true&amp;width=940&amp;height=40&amp;lines=Vector+table+and+linker+script+written+by+hand;Two+RFID+readers%2C+two+LCDs%2C+two+servo+gates;MCAL+under+ECUAL%2C+one+return+type+throughout" alt="Typing animation"/>
</a>

<br/>

![C](https://img.shields.io/badge/C-bare%20metal-4338CA?style=for-the-badge&logo=c&logoColor=white)
![STM32](https://img.shields.io/badge/STM32F103C6-Cortex--M3-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![CubeIDE](https://img.shields.io/badge/STM32CubeIDE-arm--none--eabi--gcc-03234B?style=for-the-badge)
![Proteus](https://img.shields.io/badge/Proteus-simulation-1B6E3C?style=for-the-badge)

![Kind](https://img.shields.io/badge/kind-term%20project-4338CA?style=flat-square)
![Slots](https://img.shields.io/badge/slots-3-8957E5?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-2EA44F?style=flat-square)

<br/>

<table align="center">
<tr>
<td align="center"><h2>7</h2><sub>MCAL<br/>drivers</sub></td>
<td align="center"><h2>6</h2><sub>ECUAL<br/>drivers</sub></td>
<td align="center"><h2>2</h2><sub>UARTs<br/>entry and exit</sub></td>
<td align="center"><h2>3</h2><sub>parking<br/>slots</sub></td>
<td align="center"><h2>0</h2><sub>vendor HAL<br/>calls</sub></td>
</tr>
</table>

<br/>

**[Overview](#overview) · [Wiring](#wiring) · [Layers](#layers) · [Boot](#boot) · [Entering](#enter) · [Exiting](#exit) · [Build](#build) · [Limits](#limits) · [Layout](#layout) · [Author](#author)**

</div>

<br/>

<a id="overview"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Overview&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Overview"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=818CF8&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=A+gate+that+opens+for+a+known+card+and+waits+for+the+car" alt="Section subtitle"/>
</div>

A three-slot car park controller on an STM32F103C6. Two RFID readers sit at the entry and the exit, each on its own UART. Two servo motors drive the barriers. Two 16x2 LCDs show the driver one thing each: the entry display carries the slot count, the exit-side display is used by the administrator to type the accepted card IDs at boot. Two PIR sensors tell the controller that a car has actually passed the barrier before it closes again.

The firmware is written from the vector table upwards: a hand-written assembly startup file, a linker script, a device header with the register map, then GPIO, RCC, EXTI, timers, UART, I2C and SPI, then the LCD, keypad, servo, LED, button and EEPROM drivers, then the application.

### 📇 Project card

| | |
|---|---|
| 🏷 **Type** | Term project, bare-metal firmware |
| 🎯 **Target** | STM32F103C6, ARM Cortex-M3, 64 KB flash / 20 KB RAM |
| 🧰 **Toolchain** | STM32CubeIDE, `arm-none-eabi-gcc`, GNU Make |
| 🧪 **Simulation** | `Proteus/Smart_CAR_Parking__.pdsprj` |
| 🔑 **Entry rule** | a 3-digit card ID from the reader, matched against 3 admin IDs typed at boot |
| 📜 **Licence** | MIT |

<br/>

<a id="wiring"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Wiring&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Wiring"/>
</div>

![Circuit](Docs/Circuit.png)

| Part | Pins | Mode |
|---|---|---|
| Main LCD (`LCD1`) | `PA5` RS, `PA6` EN, `PA12`–`PA15` D4–D7 | 4-bit, RW not used; shows the slot count |
| Admin LCD (`LCD2`) | `PB11` RS, `PB10` EN, `PB12`–`PB15` D4–D7 | 4-bit, RW not used; used for ID entry at boot |
| 3x4 keypad | rows `PB0`, `PB1`, `PB3`, `PB4`; columns `PB5`, `PB6`, `PB7` | scanned, mapped in `KeyPad_Keys` |
| Entry servo | Timer2 channel 1 | PWM, 0° closed, 90° open |
| Exit servo | Timer2 channel 2 | PWM, 0° closed, 90° open |
| Green LED | `PA11` | active low |
| Red LED | `PA0` | active low |
| Entry PIR | `PA7` | floating input |
| Exit PIR | `PA1` | floating input |
| Entry RFID reader | `USART1`, 115200 8N1 | RXNE interrupt |
| Exit RFID reader | `USART2`, 115200 8N1 | RXNE interrupt |

<br/>

<a id="layers"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=The%20Layers&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="The Layers"/>
</div>

```mermaid
flowchart TD
    MAIN["Src/main.c<br/>the whole application"]
    APP["Core/APP/App.c<br/>APP_Init and APP_Mode (empty)"]
    ECU["Core/ECUAL<br/>KeyPad · LCD · ServoMotor · Led · Button · EEPROM"]
    MCAL["Core/MCAL<br/>GPIO · RCC · EXTI · Timer · UART · I2C · SPI"]
    UTIL["Core/Utilities<br/>MCU_Config.h · STM32F103C6.h"]
    START["Startup/<br/>startup_stm32f103c6tx.s · STM32F103C6TX_FLASH.ld"]
    HW[["Cortex-M3 core and peripherals"]]

    MAIN --> APP
    MAIN --> ECU
    ECU --> MCAL
    MCAL --> UTIL
    START --> MAIN
    MCAL --> HW

    style MAIN fill:#4338CA,color:#fff
    style ECU fill:#6366F1,color:#fff
    style MCAL fill:#818CF8,color:#fff
    style START fill:#312E81,color:#fff
```

| Layer | Contents |
|---|---|
| `Startup/` | `startup_stm32f103c6tx.s` (vector table, reset handler) and `STM32F103C6TX_FLASH.ld` (flash and RAM layout) |
| `Core/MCAL/` | `GPIO`, `RCC`, `EXTI`, `Timer`, `UART`, `I2C`, `SPI`, all returning `Std_ReturnType` |
| `Core/ECUAL/` | `LCD` (4-bit and 8-bit), `KeyPad` (rows, columns, key map), `ServoMotor`, `Led`, `Button`, `EEPROM_AT24C512B` |
| `Core/Utilities/` | `MCU_Config.h` (clock and NVIC helpers) and `STM32F103C6.h` (register definitions for the part) |
| `Src/` | `main.c`, plus the CubeIDE `syscalls.c` and `sysmem.c` |

<br/>

<a id="boot"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Boot%20Sequence&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Boot Sequence"/>
</div>

```mermaid
flowchart TD
    A(["Power on"]) --> B["RCC clocks: GPIOA, GPIOB, AFIO"]
    B --> C["KeyPad_Init, Timer2, both servos"]
    C --> D["UART1 + UART2 at 115200<br/>RXNE interrupt callbacks"]
    D --> E["Lcd_Init LCD1 and LCD2, LEDs_Init, PIRs_Iint"]
    E --> F["Store_IDs_From_Admin<br/>3 IDs of 3 digits on LCD2"]
    F --> G["LCD_Welcome: Welcome in / Tanta Parking"]
    G --> H["LCD_Display_Empty_Slots: Empty Slots=3"]
    H --> I(["Main loop"])

    style A fill:#4338CA,color:#fff
    style F fill:#B45309,color:#fff
    style I fill:#4338CA,color:#fff
```

`Store_IDs_From_Admin()` is the interactive part: for each of three IDs it prints `Enter ID #n` and `ID: ` on `LCD2`, then takes digits from the keypad. `#` finishes an ID early, `*` deletes the last digit, and every key press is followed by a 30 ms delay as debounce. The three IDs live in `Admin_IDs[3][3]` in RAM.

<br/>

<a id="enter"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Entering&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Entering"/>
</div>

The main loop reads three bytes from `USART1` into `pass[]`, then checks the flags the interrupt callbacks set:

```text
loop:
  read 3 bytes from UART1  → pass[3]
  read 1 byte from UART2
  if enterFlag: enter()
  if exitFlag:  exit()
```

```mermaid
flowchart TD
    A(["enterFlag set"]) --> B{"slots == '0'?"}
    B -->|yes| C["LCD: Parking is Full<br/>wait 1 s"] --> Z(["return"])
    B -->|no| D{"pass matches<br/>one of 3 admin IDs?"}
    D -->|no| E["LCD: Worng ID<br/>LCD: tray again<br/>wait 2 s"] --> Z
    D -->|yes| F["green LED on<br/>entry servo up"]
    F --> G{"entry PIR high?"}
    G -->|not yet| G
    G -->|yes| H["servo down<br/>green LED off<br/>slots--"]
    H --> Z2(["return"])

    style A fill:#4338CA,color:#fff
    style F fill:#16A34A,color:#fff
    style C fill:#B3261E,color:#fff
    style E fill:#B3261E,color:#fff
```

The gate does not close on a timer: it waits in a `while (!PIR2)` loop until the entry PIR sees the car pass, then lowers the barrier. That is the one place where the firmware blocks on the outside world.

<br/>

<a id="exit"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Exiting&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Exiting"/>
</div>

`Exit_Fun()` is deliberately simpler — the exit side trusts the reader:

1. raise the exit servo,
2. wait for the exit PIR on `PA1`,
3. lower the servo,
4. increment `Available_Slots`.

No ID is checked on the way out, which is the usual design for a car park: you can always leave.

<br/>

<a id="build"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Build%20and%20Simulate&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Build and Simulate"/>
</div>

```bash
git clone https://github.com/Mahmoud976/STM32-Smart-Car-Parking-System.git
```

1. **STM32CubeIDE** → *File → Import → Existing Projects into Workspace* → pick the cloned folder. The project already carries the startup file, the linker script and the include paths, so nothing needs generating from a `.ioc`.
2. *Project → Clean…*, then build with the hammer icon (`Ctrl + B`). The toolchain is `arm-none-eabi-gcc`; the build produces `Full_Project_2.elf` plus `.hex` and `.bin` if those outputs are enabled.
3. **Proteus**: open `Proteus/Smart_CAR_Parking__.pdsprj`, point the STM32 at the built `.hex`, and run. The boot sequence asks for three IDs on the exit LCD; type them on the keypad, then send three bytes to `USART1` to open the entry gate.

The control flow diagram that ships with the project:

![Control flow](Docs/ControlFlow-main.png)

<br/>

<a id="limits"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Known%20Limits&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Known Limits"/>
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=16&amp;pause=900&amp;color=818CF8&amp;center=true&amp;vCenter=true&amp;width=860&amp;height=28&amp;lines=State+lives+in+RAM%2C+and+the+slot+count+has+no+ceiling" alt="Section subtitle"/>
</div>

<details open>
<summary><b>⚠️ Honest notes</b></summary>

<br/>

| Limit | Detail |
|---|---|
| **Nothing is persisted** | The slot count is the character `Available_Slots = '3'` in RAM. A power cycle resets the car park to three empty slots, and the three admin IDs are lost — they have to be typed again at every boot. The `EEPROM_AT24C512B` driver is written and compiled but the application never calls it. |
| **The slot count has no upper bound** | `Exit_Fun()` increments `Available_Slots` unconditionally, so an exit without a matching entry can push it past `'3'`. Only `'0'` is checked on the way in. |
| **The reader protocol is a stub** | The entry path reads exactly three bytes and compares them with three stored digits; the exit path reads one byte. Real RFID readers send a card serial in a frame, and nothing here parses a frame, checks a checksum or handles a partial read. Both callbacks echo the received byte back to the reader. |
| **The main loop blocks on the PIRs** | `while (!PIR2)` and `while (!PIR1)` spin until a car is detected, so the loop cannot service anything else while a barrier is open. The PIRs are also sampled once, not debounced or held for a minimum time. |
| **The admin display is shared** | `LCD2` is used both for the boot-time ID entry and as the exit-side display, so the two roles cannot run at the same time. |
| **`App.c` is empty** | `APP_Init()` and `APP_Mode()` have empty bodies; all application logic lives in `main.c`. The layer exists for the architecture, not for the code. |
| **The keypad is 3x4, not 4x4** | The pin map and `KeyPad_Keys[4][3]` describe a 12-key pad. The technical report and the earlier README describe a 4x4 keypad. |
| **No tests, no CI** | Verification was in Proteus. `CHANGELOG.md` records the fixes made after the first successful build. |

</details>

<br/>

<a id="layout"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Repository%20Layout&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Repository Layout"/>
</div>

```text
STM32-Smart-Car-Parking-System/
├── Core/
│   ├── APP/App.c, App.h              # empty application layer
│   ├── MCAL/                         # GPIO, RCC, EXTI, Timer, UART, I2C, SPI
│   ├── ECUAL/                        # KeyPad, LCD, ServoMotor, Led, Button, EEPROM
│   └── Utilities/                    # MCU_Config.h, STM32F103C6.h
├── Src/
│   ├── main.c                        # the application
│   ├── syscalls.c
│   └── sysmem.c
├── Startup/
│   ├── startup_stm32f103c6tx.s       # vector table and reset handler
│   └── STM32F103C6TX_FLASH.ld        # linker script
├── Proteus/Smart_CAR_Parking__.pdsprj
├── Docs/
│   ├── Circuit.png
│   ├── ControlFlow-main.png
│   └── Technical_Report.md
├── CHANGELOG.md
└── LICENSE
```

<br/>

<a id="author"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&amp;section=header&amp;text=Author&amp;fontSize=34&amp;color=0:4338CA,100:111033&amp;height=70&amp;fontColor=ffffff&amp;animation=scaleIn&amp;fontAlignY=52" width="100%" alt="Author"/>
</div>

**Mahmoud Saleh** — embedded systems engineer
[GitHub](https://github.com/Mahmoud976) · [LinkedIn](https://www.linkedin.com/in/mahmoud-m-saleh/)

Licensed under the [MIT License](LICENSE).

<br/>

<div align="center">

<sub>A vector table, a linker script, and two gates that wait for the car.</sub>

⭐ **If this project is useful to you, a star helps it reach other embedded engineers.**

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:4338CA,50:312E81,100:111033&amp;height=120&amp;section=footer" width="100%" alt="footer"/>

</div>
