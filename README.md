<p align="center"><img src="docs/cover.webp" alt="JARVIS · Lanzador de espacios de trabajo" width="880"></p>

# JARVIS / Workspace Launcher

Abrí tus apps, navegador y terminales de Windows en el monitor que elegiste. Armá un perfil para cada espacio de trabajo y lanzalo con **dos aplausos**, **un comando de voz**, **un atajo** o desde **la bandeja del sistema**.

## Qué hace

| Función | Qué podés configurar |
| :--- | :--- |
| Perfiles | Un conjunto de apps y terminales para cada proyecto. |
| Ventanas | Monitor, pantalla completa o media pantalla, orden y capa. |
| Lanzamiento | Reutiliza ventanas abiertas cuando puede, en vez de abrir copias. |
| Sonido y voz | Detección con PANNs y reconocimiento local con Vosk; hay activadores independientes. |
| Inicio automático | Activación opcional cuando arranca Windows. |

## Arranque rápido

**Requisitos:** Windows 10/11 y Python 3.10 o posterior. El micrófono es para los modos de aplauso y voz.

```powershell
git clone https://github.com/zonfriq/JARVIS.git
cd JARVIS
python -m pip install -r requirements.txt
python config_gui.py
python workspace.py
```

En el editor, agregá las apps y terminales al perfil y elegí su monitor y posición. Podés iniciar el perfil desde la bandeja aunque no uses el micrófono. Si usás Vosk, seleccioná un modelo que corresponda al idioma del comando.

## Archivos principales

- [`config_gui.py`](./config_gui.py): editor de perfiles, aplicaciones y disparadores.
- [`workspace.py`](./workspace.py): lanzador y control desde la bandeja.
- [`workspace-config.example.json`](./workspace-config.example.json): punto de partida para configurar un perfil.
- [`build.bat`](./build.bat): genera `dist/WorkspaceLauncher.exe` con PyInstaller y copia la configuración. Probá primero el flujo desde Python.

### Configuración avanzada

<details>
<summary>Opciones de sonido, posición y scripts alternativos</summary>

| Clave | Para qué sirve |
| :--- | :--- |
| `czulosc_klasniecia` | Umbral de volumen del micrófono. |
| `zdarzenie_dzwiekowe`, `liczba_zdarzen` | Tipo de sonido y cuántas veces debe repetirse. |
| `cooldown`, `czulosc_nn` | Tiempo entre detecciones y umbral de confianza de la red. |
| `hotkey` | Atajo para iniciar el perfil. |
| `slowa_kluczowe`, `jezyk_mowy` | Palabras activadoras e idioma del reconocimiento. |

Las posiciones son `full`, `left` y `right`; la capa puede ser normal, superior o de fondo. Desde la bandeja también podés detener el espacio de trabajo y abrir la configuración.

Para disparadores separados, consultá [`clap-trigger.py`](./clap-trigger.py) y [`voice-trigger.py`](./voice-trigger.py). Hay alternativas de automatización en [PowerShell](./workspace-launcher.ps1) y [AutoHotkey](./workspace-hotkey.ahk).

</details>

## Licencia

El README original indicaba MIT. No hay un archivo `LICENSE` independiente en este repositorio.
