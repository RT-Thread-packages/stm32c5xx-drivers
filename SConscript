import os
from building import *

cwd = GetCurrentDir()
src = Split('''
hal/stm32c5xx_hal.c
hal/stm32c5xx_hal_cortex.c
hal/stm32c5xx_hal_gpio.c
hal/stm32c5xx_hal_rcc.c
''')

if GetDepend('RT_USING_SERIAL'):
    src += ['hal/stm32c5xx_hal_uart.c']

group = DefineGroup('STM32C5-HAL', src, depend=['PKG_USING_STM32C5_HAL_DRIVER'],
                    CPPPATH=[os.path.join(cwd, 'hal'), os.path.join(cwd, 'll')])
Return('group')
