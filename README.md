Use the following CMD in Windows PS (with admin-rights) to enabel Seriel-Communication with the Board in the WSL:
usbipd attach --wsl --hardware-id 0483:3752 --auto-attach

Connection Test:
/opt/st/stm32cubeclt_1.22.0/STM32CubeProgrammer/bin/STM32_Programmer_CLI -c port=SWD

## License

The project code (e.g. `Core/Src/vesc_can.c`, `Core/Inc/vesc_can.h` and the user code
sections of the CubeMX-generated files) is licensed under the [MIT License](LICENSE).

Third-party components keep their own licenses:

| Component | License | Copyright |
|---|---|---|
| `Drivers/STM32C0xx_HAL_Driver` | BSD-3-Clause ([LICENSE.txt](Drivers/STM32C0xx_HAL_Driver/LICENSE.txt)) | STMicroelectronics |
| `Drivers/BSP/STM32C0xx_Nucleo` | BSD-3-Clause ([LICENSE.txt](Drivers/BSP/STM32C0xx_Nucleo/LICENSE.txt)) | STMicroelectronics |
| `Drivers/CMSIS` | Apache-2.0 ([LICENSE.txt](Drivers/CMSIS/LICENSE.txt)) | Arm Limited / STMicroelectronics |
| `startup_stm32c092xx.s`, `STM32C092xx_FLASH.ld`, `Core/Src/system_stm32c0xx.c`, `Core/Src/syscalls.c`, `Core/Src/sysmem.c` and other CubeMX-generated code | BSD-3-Clause | STMicroelectronics |

The VESC CAN code is an independent implementation of the publicly documented
VESC CAN protocol and contains no code from the GPL-licensed VESC firmware.
