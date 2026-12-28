# CLIPPER — Instalación desde cero (Windows 10 u 11)

**Desarrollado por DEVTRES404**

Esta guía explica cómo instalar, iniciar y utilizar CLIPPER en Windows 10 u 11.

CLIPPER permite capturar y crear clips de transmisiones y videos de YouTube y Twitch, con formato vertical 9:16 y subtítulos automáticos.

## 1. Antes de empezar

Necesitas:

- Windows 10 u 11.
- Conexión a internet.
- La carpeta comprimida de CLIPPER.
- Permisos para instalar programas en Windows.

**Importante:** extrae el archivo ZIP antes de comenzar. No ejecutes CLIPPER directamente desde dentro del ZIP.

## 2. Instalar los requisitos

Abre PowerShell o la terminal de Visual Studio Code y ejecuta estos comandos, uno por uno:

### Node.js

```powershell
winget install -e --id OpenJS.NodeJS.LTS
```

### Python 3.12

```powershell
winget install -e --id Python.Python.3.12
```

### FFmpeg

```powershell
winget install -e --id Gyan.FFmpeg
```

Si no puedes instalarlos mediante Winget, puedes descargarlos desde sus páginas oficiales:

- Node.js: https://nodejs.org/
- Python: https://www.python.org/downloads/
- FFmpeg: https://www.gyan.dev/ffmpeg/builds/

Al instalar Python, marca la opción **Add python.exe to PATH**.

Después de instalar los requisitos, cierra y vuelve a abrir PowerShell.

## 3. Instalar CLIPPER

Entra en la carpeta donde se encuentra el archivo `server.js`.

Abre una terminal en esa carpeta y ejecuta:

### Instalar dependencias de Node.js

```powershell
npm install
```

### Instalar herramientas de video y subtítulos

```powershell
python -m pip install -U "yt-dlp[default,curl-cffi]" faster-whisper
```

Espera a que finalicen las instalaciones.

## 4. Iniciar CLIPPER

Tienes dos formas de iniciar el programa.

**Opción 1:**

Haz doble clic en:

```text
Start CLIPPER.bat
```

**Opción 2:**

Desde PowerShell, dentro de la carpeta del proyecto, ejecuta:

```powershell
npm start
```

Cuando el servidor esté funcionando, abre tu navegador y entra en:

http://localhost:3547

Si aparece la pantalla de presentación, pulsa **ENTRAR A LA PÁGINA**.

**Importante:** no cierres la ventana negra de PowerShell mientras estés utilizando CLIPPER.

## 5. Cómo utilizar CLIPPER

1. Abre CLIPPER desde el navegador.
2. Entra en la sección **Capturar e importar**.
3. Selecciona YouTube o Twitch.
4. Pega el enlace del directo o video.
5. Pulsa **Añadir & bufferear**.
6. Espera a que se procese el contenido.
7. Accede a la biblioteca para revisar los clips generados.

Los clips pueden visualizarse, editarse, descargarse o eliminarse desde la biblioteca, según las funciones disponibles en la aplicación.

## 6. Formato de los clips

Las plataformas compatibles son:

- **YouTube:** clips verticales en formato 9:16.
- **Twitch:** clips verticales en formato 9:16.

## 7. Subtítulos automáticos

CLIPPER utiliza Faster-Whisper para generar subtítulos.

La primera vez que se utilice, puede descargar el modelo necesario. Este proceso requiere conexión a internet y puede tardar.

## 8. Solución de problemas

### PowerShell no reconoce npm

Cierra y vuelve a abrir la terminal. Comprueba que Node.js esté instalado correctamente.

### Python no funciona

Comprueba que Python esté instalado y que esté agregado al PATH de Windows.

### FFmpeg no funciona

Comprueba que FFmpeg esté instalado y que su carpeta `bin` esté agregada al PATH.

### CLIPPER no abre en el navegador

Comprueba que la ventana de PowerShell siga abierta y que el servidor esté funcionando.

Después, vuelve a cargar:

http://localhost:3547

### Error al procesar un enlace

Actualiza yt-dlp:

```powershell
python -m pip install -U "yt-dlp[default,curl-cffi]"
```

### Problemas con los subtítulos

Actualiza Faster-Whisper:

```powershell
python -m pip install -U faster-whisper
```

### El archivo Start CLIPPER.bat no funciona

Abre PowerShell dentro de la carpeta del proyecto y ejecuta:

```powershell
npm start
```

## 9. Uso posterior

Después de completar la instalación, no necesitas repetir todos los pasos cada vez que quieras utilizar CLIPPER.

En los siguientes usos:

1. Abre la carpeta de CLIPPER.
2. Ejecuta `Start CLIPPER.bat`.
3. Abre http://localhost:3547 en el navegador.
4. Utiliza el programa.

Recuerda mantener abierta la ventana del servidor mientras utilizas la aplicación.

## 10. Publicación en YouTube

Si la función está habilitada en tu instalación, puedes conectar tu cuenta desde la sección **Publicar** para utilizar las opciones de publicación disponibles.

## 11. Información del desarrollador

**CLIPPER**

Desarrollado por **DEVTRES404**.

Copyright © 2026 DEVTRES404.

Todos los derechos reservados.

Este documento corresponde a la instalación y utilización de CLIPPER en Windows 10 y Windows 11.
