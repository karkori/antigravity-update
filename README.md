# antigravity-update

Script de Linux para mantener actualizados **Antigravity Desktop**, **Antigravity IDE** y la **CLI `agy`** desde sus canales oficiales. Si algún componente no está instalado, avisa y ofrece instalarlo.

> Proyecto no oficial. No está afiliado a Google.

## Características

- Actualiza Antigravity Desktop, Antigravity IDE y la CLI `agy`.
- Detecta componentes ausentes y pregunta cuáles quieres instalar.
- Descarga los artefactos oficiales, los valida y sustituye la instalación de forma atómica.
- Pide confirmación antes de cerrar las apps y avisa si puede haber un agente o tarea en curso.
- Conserva un único respaldo de cada app y revierte automáticamente si falla la verificación.
- No deja archivos temporales ni descargas sueltas.
- No degrada una versión instalada más nueva que la publicada.
- `--check` para comprobar sin modificar nada.

## Requisitos

- Linux x86_64 o ARM64.
- `bash`, `curl`, `jq`, `tar`, `python3`, `flock` y `sudo`.
- Acceso a `antigravity.google`, `storage.googleapis.com`, `edgedl.me.gvt1.com` y los servicios de actualización `*.run.app`.

## Instalación

```bash
git clone https://github.com/karkori/antigravity-update.git
cd antigravity-update
install -m 755 antigravity-update ~/.local/bin/antigravity-update
```

Asegúrate de que `~/.local/bin` está en tu `PATH`.

## Uso

```bash
# Comprobar actualizaciones y componentes ausentes
antigravity-update --check

# Actualizar de forma interactiva
antigravity-update

# Instalar lo que falte y actualizar el resto sin preguntar
antigravity-update --install-missing --yes

# Actualizar solo lo instalado, sin preguntar
antigravity-update --skip-missing --yes
```

### Opciones

| Opción | Descripción |
|---|---|
| `-c`, `--check` | Solo comprueba. Sale con código `10` si hay algo que actualizar o instalar. |
| `-i`, `--install-missing` | Instala los componentes ausentes sin preguntar. |
| `--skip-missing` | Omite los componentes ausentes sin preguntar. |
| `-y`, `--yes` | No pide confirmación. Si faltan componentes, los omite salvo que uses `--install-missing`. |
| `-f`, `--force` | Reinstala las apps y fuerza la comprobación de `agy`. |
| `--clean` | Borra los respaldos al terminar. |
| `-h`, `--help` | Muestra la ayuda. |

Cuando falta más de un componente, el modo interactivo muestra un menú como este:

```text
Componentes no instalados:
  1) Antigravity Desktop
  2) Antigravity IDE
  3) CLI agy
¿Qué quieres instalar? Números separados por espacios, "todos" o "ninguno" [ninguno]:
```

## Qué hace

1. Consulta los feeds oficiales de versión de cada componente.
2. Compara la versión publicada con la instalada.
3. Si falta algo, avisa y pregunta si quieres instalarlo.
4. Descarga el artefacto en un directorio temporal y valida su contenido y versión.
5. Pide confirmación antes de cerrar las aplicaciones que estén abiertas.
6. Instala o actualiza, ajusta propietario y permisos, y crea lanzadores e iconos si faltan.
7. Verifica el resultado; si algo falla, restaura la versión anterior.
8. Elimina los temporales y muestra un resumen.

## Rutas

| Componente | Instalación | Respaldo |
|---|---|---|
| Antigravity Desktop | `/opt/Antigravity` | `/opt/Antigravity.bak` |
| Antigravity IDE | `/opt/AntigravityIDE` | `/opt/AntigravityIDE.bak` |
| CLI `agy` | `~/.local/bin/agy` o `~/.gemini/bin/agy` | — |

El script prefiere `~/.local/bin/agy` (la copia del `PATH`) y, si no existe, usa la que gestiona Antigravity en `~/.gemini/bin/agy`.

## Notas

- El IDE se actualiza desde su feed en vivo, no desde el HTML estático de la página de descargas.
- Si la versión instalada del IDE es más nueva que la publicada, el script no la degrada; solo lo indica.
- Las apps se cierran únicamente después de confirmarlo, salvo que uses `--yes`.
- El script modifica rutas en `/opt`, por lo que las instalaciones y actualizaciones de las apps piden `sudo`.

## Solución de problemas

- **`Falta el comando requerido`**: instala el paquete correspondiente (`jq`, `curl`, `python3`, etc.).
- **No detecta un componente**: revisa que esté en la ruta esperada (`/opt/Antigravity`, `/opt/AntigravityIDE` o `~/.local/bin/agy`).
- **El IDE muestra “Update Available”**: ejecuta `antigravity-update --check`. Puede que el canal en vivo ofrezca una versión anterior a la tuya.
- **Error con `chrome-sandbox`**: el script lo deja en `root:root` y modo `4755`; comprueba que `/opt` no esté en un sistema de archivos `nosuid`.

## Descargo de responsabilidad

Uso bajo tu responsabilidad. El script mueve instalaciones en `/opt` y puede cerrar aplicaciones abiertas.
