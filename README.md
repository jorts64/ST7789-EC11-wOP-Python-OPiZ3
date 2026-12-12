
# ST7789 + EC11 para Orange Pi Zero 3

Port Linux de la [librería MicroPython](https://github.com/jorts64/MicroPythonLibrariesS2mini/tree/main/TFT%20ST7789%20con%20encoder%20EC11) de Jordi Orts. Mantiene sus nombres de clases y el modelo de uso: `ST7789`, `ST7789Graphics`, `EC11`, `color565()`, dibujo en framebuffer y `show()` para actualizar la pantalla. La plataforma cambia `machine.Pin/SPI` y `framebuf` por `wiringOP-Python`, `spidev` y un framebuffer RGB565 en Python.

## API portada

- `ST7789`: inicialización, rotación, offsets, inversión, orden BGR/RGB y dibujo directo básico.
- `ST7789Graphics`: framebuffer y métodos `fill`, `pixel`, `line`, `hline`, `vline`, `rect`, `fill_rect`, `ellipse`, `poly`, `scroll`, `blit`, `text`, `draw_text`, `charset`, `draw_png`/`image` y `show(x, y, w, h)`.
- `EC11.poll()` devuelve `(pasos, pulsación)` y `poll_key0()` lee el botón independiente.
- `vga2_fonts_8x8.py` y `vga2_fonts_8x16.py` son las fuentes originales; las funciones `battery`, `bar_done` y `vumeter` de la fuente 8x16 siguen dibujando con `gfx.draw_text()`.

El framebuffer de 320×240 usa 153.600 bytes. Pillow se usa para decodificar PNG; las fuentes VGA2 se dibujan desde sus bitmaps y no dependen de Pillow.

## Pines de la configuración actual

SPI1 usa MOSI wPi 11, SCLK wPi 14 y CE1 wPi 15; I2C3 ocupa wPi 0/1. CE1 es el chip-select nativo de SPI1: conecta CS de la pantalla al pin físico 24 y déjalo en ALT4. El kernel lo controla; no lo configures como GPIO ni llames `digitalWrite` sobre él. La aplicación abre normalmente `/dev/spidev1.1` (confirma el nombre con `ls /dev/spidev*`).

UART5 se ha deshabilitado en los overlays para liberar sus pines y usarlos como GPIO. La asignación actual es:

| Señal | wPi | GPIO H616 / nombre | Físico |
|---|---:|---|---:|
| CS (SPI1 CE1) | 15 | CE.1 | 24 |
| DC | 16 | PC10 | 26 |
| RESET | 13 | PC7 | 22 |
| EC11 A | 2 | PC9 | 7 |
| EC11 B | 10 | PC14 | 18 |
| EC11 PUSH | 4 | RXD.5 / GPIO 227 | 10 |
| KEY0 | 3 | TXD.5 / GPIO 226 | 8 |

Los ejemplos `test1_st7789_ec11.py`, `test2_st7789_ec11.py` y `test3_st7789_ec11.py` ya están adaptados a esta configuración. `PUSH` es el pulsador integrado en el EC11; `KEY0` es el botón independiente. Los GPIO deben recibir señales de 3,3 V y compartir GND con el módulo.

## Instalar y ejecutar

Se ha seguido la instalación detallada en la revista [Cheap Chip](https://www.jorts.net/cheapchip/) en su [número 3](https://www.jorts.net/cheapchip/003/CheapChip-003.pdf) de Diciembre de 2026.

Instala `python3-spidev`, Pillow y la distribución de `wiringpi`/wiringOP-Python que proporcione `import wiringpi`. Habilita SPI1 en el overlay y confirma los nombres de dispositivo y permisos:

```sh
ls -l /dev/spidev*
sudo python3 example.py
```

El mapeo de bus a `/dev/spidev1.1` depende de los overlays y del kernel. Si tu CE1 aparece en otro dispositivo, ajusta `spi.open(bus, device)` en `example.py`. La librería supone que `wiringpi.wiringPiSetup()` usa numeración wPi, como la salida de `gpio readall`.

## Adaptar a tu panel

El ejemplo configura la pantalla apaisada de 320×240 con `rotation=1`, que coincide con los ejemplos del repositorio. Ajusta `width`, `height`, `rotation`, `x_offset` y `y_offset` para tu unidad. Algunos módulos ST7789 necesitan offsets distintos. Si los colores rojo y azul aparecen intercambiados, cambia `bgr`; si el contraste de colores es negativo, cambia `invert`. SPI está a 20 MHz en modo 0 y se puede reducir si hay errores de comunicación.

Copia juntos `st7789_ec11.py`, `vga2_fonts_8x8.py` y `vga2_fonts_8x16.py`. Los PNG deben poder abrirse con Pillow y caber en el framebuffer; se admiten transparencias mediante conversión RGBA. Para dibujar una imagen, llama `gfx.draw_png(ruta, x, y)` y luego `gfx.show()`.

## Correspondencia con los ejemplos originales

Los tres ejemplos conservan el patrón de uso de la librería original: inicializar `spi`, `lcd`, `gfx` y `knob`, dibujar en `gfx`, actualizar con `gfx.show()` y consultar el encoder en un bucle. En Orange Pi, `EC11` recibe números wPi y el SPI se abre mediante `spidev`.

## Conversion de imágenes

Con esta orden en un PC con Debian 13 que tenga ImageMagick 7 se puede convertir una imagen (entrada.jpg) a un archivo PNG (salida.png) que cumple los requisitos de gfx.draw_png. La imagen resultante tendrá un tamaño 320x240, con fondo negro y centrada en caso necesario:

~~~
magick entrada.jpg \
  -auto-orient \
  -background black -alpha remove -alpha off \
  -resize 320x240 \
  -gravity center -extent 320x240 \
  -depth 8 -interlace none \
  PNG24:salida.png
~~~

|![TFT 1.8" anterior](img/TFTa.png)|![TFT 2.4" anterior](img/TFTb.png)|
| --- | --- |
|![TFT 1.8" posterior](img/TFTc.png)|![TFT 2.4" posterior](img/TFTd.png)|
