# nes-emu

Un emulador NES en C++17.

## Compilación

### Instalando dependencias

* Windows (MinGW-w64)
    ```
    pacman -S mingw-w64-x86_64-cmake mingw-w64-x86_64-sdl3
    ```
* Ubuntu
    ```
    apt-get install cmake libsdl3-dev
    ```
* Mac OS X
    ```
    brew install cmake sdl3
    ```

### Compilando
```
mkdir build && cd build
cmake ..
cmake --build .
```

## Uso

```
NesEmu rom_file [-s screen_scale] [-f image_filter]
opciones:
    -s    Escala a la pantalla original (tamaño predeterminado 2.0)
    -f    Filtro de imagen, uno de [nearest|linear|best] (predeterminado lineal)
```

## Controles

| Nintendo              | Emulador    |
| --------------------- | ----------- |
| Arriba, Abajo, Izq... | ↑ ↓ → ←     |
| Comenzar              | Enter       |
| Seleccionar           | Right Shift |
| A                     | Z           |
| B                     | X           |
| A (Turbo)             | A           |
| B (Turbo)             | S           |

| Estado                | Emulador    |
| --------------------- | ----------- |
| Guardar rápidamente   | F5          |
| Cargar rápidamente    | F9          |
