# esp32-container

Entorno de desarrollo para diversos ESP32 usando Docker + VS Code Dev Containers (Extensión de Visual Studio Code). Esto nace debido a la complicación de generar un ambiente de desarrollo para dispositivos ESP32, muchas configuraciones de PATHS y ESP-IDF que resultaban un poco engorroso. 

Este repositorio incluye ESP-IDF v5.5 y las extensiones VSCODE necesarias, listo para usar sin necesidad de instalar nada directamente en tu máquina.

---

## Requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Visual Studio Code](https://code.visualstudio.com/)
- Extensión [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) (`ms-vscode-remote.remote-containers`)

---

## Cómo ejecutarlo

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/esp32-container.git
cd esp32-container
```

### 2. Abrir en VS Code

```bash
code .
```

### 3. Reabrir en el contenedor

Cuando VS Code detecte el `.devcontainer`, aparecerá una notificación en la esquina inferior derecha:

```
Reopen in Container
```

Haz clic en **"Reopen in Container"**. La primera vez descargará la imagen Docker y configurará el entorno automáticamente. Este proceso puede tardar entre 5 y 15 minutos dependiendo de tu conexión.

### 4. Verificar que el entorno está listo

Una vez dentro del contenedor, abre la terminal integrada (`Ctrl+ñ`) y verifica:

```bash
idf.py --version
# ESP-IDF v5.5

which xtensa-esp-elf-gcc
# /opt/esp/tools/xtensa-esp-elf/.../bin/xtensa-esp-elf-gcc
```

---

## Abrir proyectos con el Workspace

El repositorio incluye el archivo `esp32.code-workspace` que permite abrir todos los proyectos en VS Code con la configuración correcta de ESP-IDF. Todos los proyectos dentro de este entorno puede abrirse de forma independiente y utilizar la configuración del entorno Docker.

Para usarlo:

```
Cmd+Shift+P (Mac) / Ctrl+Shift+P (Windows/Linux) → File: Open Workspace from File
```

Selecciona `esp32.code-workspace` y VS Code cargará todos los proyectos del repositorio en el explorador lateral, cada uno con su target configurado independientemente.

Para agregar un nuevo proyecto al workspace, edita `esp32.code-workspace` y agrega una entrada en `folders`:

```json
{
    "folders": [
        {
            "name": "blinky (ESP32-C6)",
            "path": "blinky"
        },
        {
            "name": "mi-nuevo-proyecto (ESP32-S3)",
            "path": "mi-nuevo-proyecto"
        }
    ]
}
```

---

## Proyecto de ejemplo — blinky

El repositorio incluye el proyecto `blinky` como punto de partida y referencia. Está configurado para **ESP32-C6** y hace parpadear el LED integrado de la placa.

### Compilar

```bash
cd /workspaces/esp32-container/blinky
idf.py build
```

### Flashear

Conecta tu ESP32-C6 por USB y ejecuta:

```bash
idf.py -p /dev/ttyUSB0 flash monitor
```

> En macOS el puerto puede aparecer como `/dev/tty.usbserial-*` o `/dev/tty.usbmodem*`. Verifica con `ls /dev/tty.*`

### Cambiar de placa

Si usas una placa diferente, cambia el target antes de compilar:

```bash
idf.py set-target esp32s3   # para ESP32-S3
idf.py set-target esp32c3   # para ESP32-C3
idf.py set-target esp32h2   # para ESP32-H2
idf.py build
```

---

## Crear un nuevo proyecto

Desde VS Code dentro del contenedor:

```
Cmd+Shift+P → ESP-IDF: New Project
```

Completa el formulario con el nombre del proyecto y la ubicación. Luego crea el `.vscode/settings.json` dentro del nuevo proyecto con el target de tu placa:

```json
{
    "idf.adapterTargetName": "esp32s3"
}
```

Y agrega el proyecto al `esp32.code-workspace`.

---

## Estructura del repositorio

```
esp32-container/
├── .devcontainer/
│   ├── devcontainer.json     ← configuración del contenedor y extensiones
│   ├── Dockerfile            ← imagen Docker con ESP-IDF v5.5
│   └── requirements.txt      ← paquetes Python con versiones fijas
├── .vscode/
│   ├── settings.json         ← configuración global de ESP-IDF
│   ├── tasks.json            ← tasks de build, flash y monitor
│   ├── launch.json           ← configuración de debug
│   └── c_cpp_properties.json ← configuración de IntelliSense
├── blinky/                   ← proyecto de ejemplo para ESP32-C6
│   ├── .vscode/
│   │   └── settings.json     ← target: esp32c6
│   ├── main/
│   │   └── blink_example_main.c
│   └── CMakeLists.txt
├── .gitignore
├── esp32.code-workspace      ← workspace con todos los proyectos
└── README.md
```

---

## Atajos de teclado

En el archivo `.vscode/task.json` se declaran diversas tareas con el objetivo de automatizar el uso de estas y mediante atajos se pueden ejecutar directamente desde el teclado:

| Tecla | Acción |
|-------|--------|
| `F2` | Build Project |
| `F3` | Flash and Monitor |
| `F4` | Monitor serial |
| `F5` | Clean Project |

> Importante: Los atajos deben configurarse en el `keybindings.json` global de VS Code (`Cmd+Shift+P → Open Keyboard Shortcuts JSON`).

---

## Entorno

Versiones de los componentes utilizados en el proyecto:

| Componente | Versión |
|-----------|---------|
| ESP-IDF | v5.5 |
| Python | 3.12.3 |
| espressif.esp-idf-extension | 1.10.2 |
| ms-vscode.cpptools | 1.30.5 |
| ms-vscode.cmake-tools | 1.22.28 |

---

## Notas

- Las versiones de todas las dependencias están fijas para garantizar reproducibilidad.
- El contenedor corre con privilegios para acceder al puerto USB/serial del ESP32.
- En Windows es necesario redirigir el puerto USB con [usbipd-win](https://github.com/dorssel/usbipd-win).