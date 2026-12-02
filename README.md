# STM32 Peripheral Projects

Five small bare-metal firmware projects on an **STM32F103C8T6 ("Blue Pill")**, each exercising one peripheral or interface end to end: configuration in STM32CubeMX, driver code on the STM32 HAL, and a test against a real host (PC or Raspberry Pi).

All projects run without an RTOS, using interrupts, DMA and the HAL callbacks.

| Project | Interface / peripheral | What it does | Tested against |
|---|---|---|---|
| [`joystick`](joystick) | ADC (2 channels) + DMA, **I2C slave**, UART | Reads a joystick's X/Y analog signals and serves them to a Raspberry Pi over I2C | Raspberry Pi running my [Linux input driver](https://github.com/wangyichengsh/raspberry_driver/tree/main/joystick) |
| [`badusb`](badusb) | **USB full-speed device, HID keyboard class** | Enumerates as a USB keyboard and types a scripted key sequence | Windows PC |
| [`fakeShell`](fakeShell) | **UART** with receive interrupts, low-power sleep | A serial "shell" that echoes input and answers each line, sleeping between characters | PC serial terminal |
| [`pwm`](pwm) | **Timers**: PWM output + PWM input capture | Generates a 1 kHz PWM signal and measures its period and pulse width with a second timer | Loopback wire |
| [`rtctest`](rtctest) | **RTC** on the 32.768 kHz LSE, backup registers | Keeps Unix time across resets and prints the date and time over UART | PC serial terminal |

Common setup: 8 MHz HSE × 9 PLL → 72 MHz system clock; USART1 on PA9 (TX) / PA10 (RX) at 115200 8N1 for debug output.

---

## joystick: ADC → I2C slave for a Raspberry Pi

A two-axis analog joystick feeds the STM32, which acts as an I2C peripheral so a Raspberry Pi (which has no ADC) can read the stick position.

This is the device side of a two-part project. The host side is a **Linux kernel input driver** for the Raspberry Pi ([`raspberry_driver/joystick`](https://github.com/wangyichengsh/raspberry_driver/tree/main/joystick)) that polls this device over I2C and exposes the stick as `/dev/input/eventX`:

```
Joystick ──analog──► STM32F103 (ADC + DMA) ──I2C @ 0x50──► Raspberry Pi 4B kernel driver ──► /dev/input/eventX
```

- **ADC:** ADC1 scans channels 3 and 4 (PA3 = X, PA4 = Y) in continuous mode, with **circular DMA** writing into `adc_value[2]`. The conversion-complete callback packs both 12-bit readings into a 4-byte little-endian buffer.
- **I2C slave:** I2C1 on PB6 (SCL) / PB7 (SDA) at 100 kHz, 7-bit address **0x50**, running in interrupt-driven *listen* mode.
  - A plain 4-byte read returns `[X_lo, X_hi, Y_lo, Y_hi]`.
  - Writing a 1-byte index (0–3) and then reading returns that single byte (register-style access).
  - The listen-complete and error callbacks re-arm listen mode, so the bus recovers after a NACK or error.
- **Heartbeat:** PC13 LED toggles every 500 ms; UART prints debug output.

**Test from the Raspberry Pi** (raw I2C, without the driver):

```bash
i2cdetect -y 1                 # device appears at 0x50
i2ctransfer -y 1 r4@0x50       # read X_lo X_hi Y_lo Y_hi
```

![demo](docs/demo.gif)

## usb-hid-keyboard: USB HID keyboard

The STM32 enumerates as a **USB HID keyboard** (it is detected as a keyboard with no driver install).

- Modified the ST USB Device Library's HID class, which defaults to a mouse: switched the interface protocol to keyboard, added a **63-byte boot-keyboard report descriptor**, and raised the IN endpoint to 8 bytes for the standard keyboard report.
- `send_key()` sends an 8-byte report (modifier byte, keycode) followed by an all-zero release report.
- Once the host has configured the device (`USBD_STATE_CONFIGURED`), it plays a one-time demo sequence: **Win+R → `chrome` → Enter**, then types `https://github.com`.

> The folder name follows the common "BadUSB" term for keystroke-injection devices. This project only opens a public web page, as a demo of the HID class.

## fakeShell: interrupt-driven UART shell

A serial console that looks like a Linux prompt (`ywang@stm32:~$`).

- One-byte `HAL_UART_Receive_IT` reception, re-armed inside `HAL_UART_RxCpltCallback`.
- Echoes each character back; on Enter it prints `<line>: command not found` and a fresh prompt.
- Between characters the core sleeps with `__WFI()` and the SysTick is suspended, so it only wakes on UART interrupts.

## pwm: PWM generation and measurement

- **Output:** TIM3 channel 1 on **PA6**, 1 MHz timer tick (prescaler 72), period 1000 → **1 kHz PWM**.
- **Input:** TIM2 in **PWM-input mode** on **PA0**. Channel 1 captures the rising edge (period) and channel 2 the falling edge (high time), with the slave controller resetting the counter on each rising edge.
- Connect PA6 → PA0. The firmware prints the measured period and pulse width (in µs) once per second.

## rtctest: real-time clock with backup domain

- RTC clocked from the **32.768 kHz LSE** crystal, with a 1-second prescaler.
- On first boot, it writes a Unix timestamp and a marker (`0x4321`) into backup register DR1. On later resets the marker is found and the time is **not** overwritten, so the clock keeps running (with a coin cell on VBAT).
- Reads the 32-bit counter (`CNTH:CNTL`), converts it with `gmtime()` and prints the timestamp, date and time every second.

---

## Build and flash

Each folder is a self-contained STM32CubeIDE / CubeMX project (`.ioc` included). They also build from VS Code with the EIDE extension (`.eide/` config); `joystick` additionally has a GNU Make build.

1. Open the project folder in STM32CubeIDE (or regenerate from the `.ioc`).
2. Build and flash over ST-Link (SWD).
3. Open a serial terminal on USART1 at 115200 8N1 for debug output.

## Known limitations / next steps

- `rtctest`: `MY_SetTimestamp()` is declared but its definition is not in the repository yet.
- `fakeShell`: the 256-byte line buffer has no length check.
- Next: move the joystick and shell into **FreeRTOS** tasks connected by a queue, and turn the shell into a real command interpreter (e.g., `adc`, `led on`, `time`).
