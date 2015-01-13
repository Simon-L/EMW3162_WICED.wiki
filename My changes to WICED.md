#### Intial attempts
First i spend many hours to make the original MXChip libraries to work with GNU GCC. I even recompiled GCC libc.a to make it compatible with the short wchar warnings.
I tried to implement lowlevel missing references from the KEIL compiler, no luck.

I gave up and try something else.
<Br /><br /><br />

#### Almost there
I forked the sources from https://github.com/CullenMoMullen/bcm-wiced-sdk. Who probably downloaded the sources from broadcom WICED sdk. I honestly dont know. <Br /><br />

I found that the BCM943362WCD4 uses also an STM32F205(STM32F215 but who cares)
First I tried to compile the wiced sources. Yeahhh it compiled :) <br />
Flashed it. But the thing would just not boot. :disappointed: 
<br /><br />

#### YEAAHHH
Somebody at seeedstudio suggested to check the pinout for the power enable pin. That was completely different than the mxchip pinout. <br /><br />

After a google I ended up at: https://github.com/MXCHIP/MICO/blob/master/Platform/EMW3162/platform.c
I copied the pinout for the WIFI chip to the WICED sources, gave it a spin and the WiFi ap was alive :smile: 
<br /><br />

#### Changes
I copied from the MICO:

	/* Wi-Fi control pins. Used by WICED/platform/MCU/wwd_platform_common.c
	 * SDIO: WWD_PIN_BOOTSTRAP[1:0] = b'00
	 * gSPI: WWD_PIN_BOOTSTRAP[1:0] = b'01
	 */
	const platform_gpio_t wifi_control_pins[] =
	{
		[WWD_PIN_POWER      ] = { GPIOC,  1 },
		[WWD_PIN_RESET      ] = { GPIOC,  5 },
	#if defined ( WICED_USE_WIFI_32K_CLOCK_MCO )
		[WWD_PIN_32K_CLK    ] = { GPIOA,  8 },
	#else
		[WWD_PIN_32K_CLK    ] = { GPIOA, 11 },
	#endif
		[WWD_PIN_BOOTSTRAP_0] = { GPIOB,  12 },
		[WWD_PIN_BOOTSTRAP_1] = { GPIOB,  13 },
	};

	/* Wi-Fi SDIO bus pins. Used by WICED/platform/STM32F2xx/WWD/wwd_SDIO.c */
	const platform_gpio_t wifi_sdio_pins[] =
	{
		[WWD_PIN_SDIO_OOB_IRQ] = { GPIOB,  13 },
		[WWD_PIN_SDIO_CLK    ] = { GPIOC, 12 },
		[WWD_PIN_SDIO_CMD    ] = { GPIOD,  2 },
		[WWD_PIN_SDIO_D0     ] = { GPIOC,  8 },
		[WWD_PIN_SDIO_D1     ] = { GPIOC,  9 },
		[WWD_PIN_SDIO_D2     ] = { GPIOC, 10 },
		[WWD_PIN_SDIO_D3     ] = { GPIOC, 11 },
	};


and replaced the it in platforms/BCM943362WCD4/platform.c.

Later i created a new platform EMW3162 which hold all these changes.
My original changes to the WICED project can be found here:
https://github.com/willemwouters/EMW3162