# ❓ Preguntas frecuentes

### ¿Por qué no viene con el juego ni la BIOS?
El juego tiene derechos de autor de sus dueños: cada persona debe usar su propia copia. En lugar de la BIOS de Sony se incluye **OpenBIOS**, libre (MIT).

### ¿Qué versiones del juego funcionan?
Todas deberían arrancar. La panorámica 16:9 funciona con **SLES-02465** (España), **SLES-02452** (Europa), **SLUS-00939** (EE. UU.) y **SLPS-03040** (Japón). La cámara libre, el 360°, el fijado de enemigo y el bloqueo funcionan con **SLES-02465** (España), **SLUS-00939** (EE. UU.) y **SLPS-03040** (Japón). En la versión japonesa el juego confirma con Círculo y cancela con Cruz.

### Windows dice «Windows protegió su PC»
Pulsa **Más información › Ejecutar de todas formas**. Aparece porque el programa no está firmado digitalmente (la firma cuesta dinero y este proyecto es gratuito).

### ¿Dónde se guardan mis partidas y la configuración?

| | Linux | Windows |
|---|---|---|
| Configuración | `~/.config/tenchu2/config.ini` | `%APPDATA%\tenchu2\config.ini` |
| Tarjetas de memoria, estados, logros | `~/.local/share/tenchu2/` | `%LOCALAPPDATA%\tenchu2\` |

> Hasta la v1.1.1 estas carpetas se llamaban `tenshu2`. Desde la v1.1.2 el launcher las renombra solo a `tenchu2` la primera vez que se abre, sin perder nada.

### ¿Por qué no aparece la resolución 3×?
El emulador tiene un fallo con este juego a 3× que deja los textos ilegibles. 1×, 2×, 4× y 5× funcionan bien.

### Con la pantalla panorámica, el HUD se ve más ancho
Es normal: el parche corrige la imagen 3D, pero los elementos 2D se estiran un poco. Puedes volver a 4:3 en **OPCIONES › Gráficos**.

### El suelo o las texturas «respiran» al mover la cámara
Pon **Corregir geometría (PGXP)** en **Máxima** (es el valor por defecto). Si tu equipo va lento con ella, bájala a **Sí**.

### ¿Cómo aviso de un fallo?
Abre un [issue](https://github.com/daetrox/kage-no-mon/issues) con una captura. Si es dentro del juego, pulsa **F12** en ese momento: guarda un volcado de la memoria en la carpeta `diagnostico` de los datos del launcher, que ayuda mucho a encontrar el problema.
