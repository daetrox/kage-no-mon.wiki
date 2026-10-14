# 🛠️ Compilar

El proyecto está en C++17 (SDL2 + OpenGL 3.3) con el núcleo **SwanStation** (GPL-3.0), parcheado para cambiar los iconos de botones del juego (`patches/`).

## Linux

Requisitos: `git`, `cmake`, `ninja`, `g++` y las cabeceras de SDL2 para X11/Wayland/OpenGL/PulseAudio.

```sh
./build.sh                       # SDL2, el núcleo SwanStation y el launcher → build/dist/
packaging/make_appimage.sh dev   # empaqueta build/dist como AppImage
```

## Windows (compilación cruzada desde Linux)

```sh
./build-windows.sh --package     # descarga llvm-mingw y SDL2 (versiones fijas), compila → .zip
```

## Versiones

GitHub Actions compila el AppImage y el `.zip` de Windows en cada cambio y, al crear una etiqueta `vX.Y.Z`, los publica juntos en una Release.

## Estructura

| Carpeta | Contenido |
|---|---|
| `src/` | Launcher: menús, frontend libretro, logros, audio, cámara libre (`free_camera.cpp`), iconos del juego (`game_buttons.cpp`), plataforma (`platform.cpp`) |
| `patches/` | Parche de SwanStation (`kage_vram`) |
| `assets/` | Fuentes, shaders, imágenes, audio y trucos |
| `packaging/` | AppImage, icono y recursos de Windows |
| `tools/` | Scripts que generan los recursos |
