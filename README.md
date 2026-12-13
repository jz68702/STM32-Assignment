# SKEE3223 Microprocessors — STM32F446RE Bare-Metal System

Register-level CMSIS implementation on the **STM32F446RE Nucleo-64** (no HAL).

## Team Members
| Name | Matric No. | GitHub |
| :--- | :--- | :--- |
| Wong Jian Zong | A25KE0422 | @jz68702 |
| Nathanael Chong Wei En | A26KE0282 | @username2 |
| Eric Yeoh Hong Jie | A25KE0074 | @username3 |
| Sik Zhi Xiang | A25KE0114 | @username4 |

## Hardware & Pin Mapping
| Peripheral | Pin | Function |
| :--- | :--- | :--- |
| User LED (`LD2`) | `PA5` | Blinky (MS1) / Pump Indicator (MS5) |
| User Button (`B1`) | `PC13` | Active-low digital input / `EXTI13` (MS2, MS4–MS5) |
| `USART2` | `PA2` (TX), `PA3` (RX) | ST-LINK Virtual COM Port @ 9600 baud 8N1 (MS2–MS5) |
| `ADC1` (Ch 0) | `PA0` | 10 kΩ potentiometer / moisture sensor (MS3, MS5) |
| LED Bar Graph | `PB0`–`PB3` | 4-LED moisture level display (MS4–MS5) |

## Milestones
- [x] **Milestone 1:** Bare-Metal Blinky (`PA5`)
- [ ] **Milestone 2:** Digital Input (`PC13`) & `USART2` Telemetry
- [ ] **Milestone 3:** Polled 12-bit `ADC1` & Millivolt Scaling
- [ ] **Milestone 4:** `SysTick`, `EXTI13`, `USART2` RX IRQ & LED Bar Graph
- [ ] **Milestone 5:** Full System Integration & Pump Hysteresis Control

## Build & Run
1. Open the project in **STM32CubeIDE** (Empty bare-metal CMSIS project).
2. Build (`Ctrl+B`) and flash via **ST-LINK** (`Run → Debug`).
3. Open a serial terminal on **STLink Virtual COM Port** at **9600 baud, 8N1**.
