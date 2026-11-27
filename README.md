# Menú estilo Wii

Mi marca personal convertida en una aplicación casera (homebrew) para Wii: en lugar de pasar diapositivas, la presentación se recorre con el puntero por un menú de canales. Se ejecuta en el emulador [Dolphin](https://dolphin-emu.org/).

**Estado:** casi terminado

## Recorrido

1. **Inicio**, al estilo del Homebrew Channel, con los botones *Wii Menu* y *Start*.
2. **Menú principal**, una cuadrícula de canales con reloj y fecha. Las casillas reaccionan al pasar el puntero.
3. **Canal de Mario Kart**, que lleva a un selector con 24 personajes y dos casillas Mii.
4. **Pantalla de error** al elegir un personaje: *Unable to read the disc*.
5. **Sobre mí**, escondida en las casillas Mii.

## Canales de la presentación

| Canal | Sección |
|---|---|
| Wii Play | Más allá de mí |
| Wii Shop | Propuesta de valor |
| Wii Sports | Mis valores, uno por deporte |
| Forecast Channel | Audiencia, con un globo que viaja hasta Málaga |
| Photo Channel | Mi historia en imágenes |
| Message Board | Contacto y huella digital con códigos QR |

Los canales comparten una misma plantilla de pantalla, así que añadir uno consiste en rellenar sus textos e imágenes.

## Tecnología

- **Lenguaje:** C/C++
- **Herramientas:** devkitPro (devkitPPC y libogc)
- **Gráficos:** GRRLIB, sobre una resolución de 640×480
- **Tipografía:** Nunito
- **Resultado:** un único `boot.dol` con las imágenes y la fuente incrustadas

## Cómo ejecutarlo

1. Instala devkitPro con el paquete *Wii Development* y comprueba que tienes GRRLIB.
2. Compila con `make` desde la carpeta del proyecto.
3. Abre el archivo `.dol` generado con Dolphin, con el mando de Wii emulado.

## Controles

| Control | Acción |
|---|---|
| Puntero | Moverse por el menú |
| A | Entrar o seleccionar |
| B | Volver |
| HOME | Salir |

## Aviso

Proyecto personal sin ánimo de lucro y sin relación con Nintendo. Los nombres, personajes y marcas citados pertenecen a sus propietarios. Los recursos originales de Nintendo no se distribuyen en este repositorio.
