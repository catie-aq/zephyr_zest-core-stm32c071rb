# Zest_Core_STM32C071RB

[Zest_Core_STM32C071RB](https://6tron.io/zest_core/zest_core_stm32c071rb_1_0_0) board support for Zephyr OS.

## Dependencies

This module depends on:

- [6TRON connector definition](https://github.com/catie-aq/zephyr_6tron-connector)

## Supported Features

The Zephyr Zest_Core_STM32C071RB board configuration supports the following hardware features:

| Type | Location | Description | Compatible |
|------|----------|-------------|------------|
| cpu | on-chip | ARM Cortex-M0+ CPU | `arm,cortex-m0+` |
| adc | on-chip | STM32 ADC | `st,stm32-adc` |
| clock | on-chip | STM32F0/G0 RCC (Reset and Clock controller) | `st,stm32f0-rcc` |
| clock | on-chip | STM32C0 HSI Clock | `st,stm32c0-hsi-clock` |
| clock | on-chip | STM32 LSE Clock | `st,stm32-lse-clock` |
| clock | on-chip | STM32 HSI48 Clock | `st,stm32-hsi48-clock` |
| dma | on-chip | STM32 DMA controller (V2) | `st,stm32-dma-v2` |
| dma | on-chip | STM32 DMAMUX controller | `st,stm32-dmamux` |
| flash_controller | on-chip | STM32 Family flash controller | `st,stm32-flash-controller` |
| gpio | on-chip | STM32 GPIO Controller | `st,stm32-gpio` |
| i2c | on-chip | STM32 I2C V2 controller | `st,stm32-i2c-v2` |
| input | on-board | Group of GPIO-bound input keys | `gpio-keys` |
| interrupt-controller | on-chip | ARMv6-M NVIC (Nested Vectored Interrupt Controller) controller | `arm,v6m-nvic` |
| interrupt-controller | on-chip | STM32G0 External Interrupt Controller | `st,stm32g0-exti` |
| led | on-board | Group of GPIO-controlled LEDs | `gpio-leds` |
| misc | on-board | GPIO pins exposed on 6TRON connector | `sixtron-bus` |
| misc | on-board | PWM pins exposed on 6TRON connector | `sixtron-pwm` |
| misc | on-board | ADC channels exposed on sixtron connector | `sixtron-adc` |
| mtd | on-chip | STM32 flash memory | `st,stm32-nv-flash` |
| phy | on-chip | This binding is to be used by all the usb transceivers which are built-in with USB IP | `usb-nop-xceiv` |
| pinctrl | on-chip | STM32 Pin controller | `st,stm32-pinctrl` |
| pwm | on-chip | STM32 PWM | `st,stm32-pwm` |
| reset | on-chip | STM32 Reset and Clock Control (RCC) Controller | `st,stm32-rcc-rctl` |
| rtc | on-chip | STM32 RTC | `st,stm32-rtc` |
| sensor | on-chip | STM32 TEMP for production calibrated sensors with a single calibration temperature | `st,stm32c0-temp-cal` |
| sensor | on-chip | STM32 VREF+ | `st,stm32-vref` |
| serial | on-chip | STM32 USART | `st,stm32-usart` |
| spi | on-chip | STM32 SPI controller with embedded Rx and Tx FIFOs | `st,stm32-spi-fifo` |
| timer | on-chip | ARMv6-M System Tick | `arm,armv6m-systick` |
| timer | on-chip | STM32 timers | `st,stm32-timers` |
| usb | on-chip | STM32 USB controller | `st,stm32-usb` |
| watchdog | on-chip | STM32 watchdog | `st,stm32-watchdog` |

See [STMicroelectronics vendor bindings](https://docs.zephyrproject.org/latest/build/dts/api/bindings.html#dt-vendor-st) for additional information.

## Usage

1. Add the Zest_Core_STM32C071RB board to your workspace using the [6TRON module](https://github.com/catie-aq/zephyr_6tron-manifest.git).
2. Compile and flash application using `west` tool:
   - Board name: `zest_core_stm32c071rb`
