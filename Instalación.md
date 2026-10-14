# 📥 Instalación

## 1. Descarga

Entra en [Releases](https://github.com/daetrox/kage-no-mon/releases/latest) y descarga el paquete de tu sistema:

| Sistema | Archivo |
|---|---|
| 🪟 Windows 10/11 (64 bits) | `KageNoMon-vX.Y.Z-windows-x64.zip` |
| 🐧 Linux (x86_64) | `KageNoMon-vX.Y.Z-x86_64.AppImage` |

## 2. Prepara la carpeta

```
📁 Kage no Mon/
├── 🥷 KageNoMon.exe  (Windows)  ·  KageNoMon-…-x86_64.AppImage  (Linux)
├── 📁 game/
│   ├── Tenchu 2 (…).cue      ← imagen de tu disco (.cue + .bin, o .chd)
│   └── Tenchu 2 (…).bin
└── 📁 bios/                  ← opcional: BIOS de tu consola
    └── scph5502.bin
```

- **Windows:** descomprime el `.zip` donde quieras; las carpetas `game` y `bios` ya vienen creadas.
- **Linux:** crea junto al AppImage la carpeta `game/`.

El launcher encuentra el disco solo en `game/`. También puedes **arrastrar** la imagen del disco sobre la ventana, o elegirla en **OPCIONES › ISO y BIOS**.

## 3. ¡A jugar!

### Windows
Abre `KageNoMon.exe`. Si aparece **«Windows protegió su PC»**, pulsa **Más información › Ejecutar de todas formas**: el programa no está firmado digitalmente.

### Linux
```sh
chmod +x KageNoMon-*.AppImage
./KageNoMon-*.AppImage
```

## La BIOS

No hace falta: viene **OpenBIOS**, libre e integrada. Si prefieres la de tu consola (por ejemplo `scph5502.bin` para PAL), cópiala en `bios/` y elígela en **OPCIONES › ISO y BIOS** o usa **Cargar BIOS nueva…**. El [[modo hardcore|Logros y modo hardcore]] exige la BIOS original.
