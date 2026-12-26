# Hamasa — LCD Animation

A little LCD animation: "Hamasa" introduces itself on the top line while a
custom character animates on the bottom line, cycling through three phrases
("Hello I'm Hamasa", "ICanPlayFootball", "Let's Dance") before repeating.

## Hardware

- 16x2 character LCD in 4-bit mode, driven by the `HLCD` driver.
- Target: AVR ATmega32 at 8 MHz.

## Structure

- `Main.c` — the three-phrase loop; each phrase runs for `Max_Time` cycles with a
  custom character toggled every 300 ms.
- `HLCD/` — LCD driver: `HLCD_interface.h`, `HLCD_config.h`, `HLCD_private.h`,
  `HLCD_program.c`, plus `BIT_MATH.h` and `STD_Types.h`.
- `MDIO/` — DIO driver used by the LCD driver, same layout.
- `BIT_MATH.h`, `STD_Types.h` — copies at the project root.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.
- `WhatsApp Video ...mp4` — demo video.

## Build and run

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf Main.c MDIO/MDIO_Program.c HLCD/HLCD_program.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

Or open the folder as an existing project in Microchip Studio 7 / AVR Eclipse.

## License

MIT, see [LICENSE](LICENSE).
