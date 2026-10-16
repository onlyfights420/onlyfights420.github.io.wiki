# Instalar WSL

WSL (*Windows Subsystem for Linux*) te da una terminal de Linux dentro de Windows, sin máquina virtual aparte ni arranque dual. Las guías de esta wiki asumen Linux, así que en Windows es el primer paso.

## Requisitos

- Windows 11, o Windows 10 versión 2004 o posterior.
- La virtualización activada en el BIOS (casi siempre viene activada; si `wsl --install` se queja, búscala como «Intel VT-x», «AMD-V» o «SVM»).

## Instalación

1. Abre **PowerShell como administrador**: clic derecho en Inicio → «Terminal (administrador)» en Windows 11, o «Windows PowerShell (administrador)» en Windows 10. La ventana azul clásica de PowerShell sirve igual.
2. Instala WSL con Debian:

   ```powershell
   wsl --install -d Debian
   ```

   Si prefieres Ubuntu, usa `wsl --install` sin más (instala Ubuntu por omisión). Las dos sirven para estas guías. Para ver todas las distribuciones: `wsl --list --online`.
3. **Reinicia** la computadora cuando te lo pida.
4. Al volver, se abre la terminal de Debian y te pide un **usuario y una contraseña de Linux**. No tienen que ser los de Windows; la contraseña es la que te pedirá `sudo`.

## Primeros pasos

Actualiza el sistema e instala lo básico:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl ca-certificates
```

Comprueba que vas en WSL 2:

```powershell
wsl --list --verbose
```

La columna `VERSION` debe decir `2`. Si dice `1`: `wsl --set-version Debian 2`.

## Usa Windows Terminal

Windows 11 ya trae **Windows Terminal**. En Windows 10 hay que instalarla: búscala en la Microsoft Store o, en PowerShell:

```powershell
winget install Microsoft.WindowsTerminal
```

Desde la flecha junto a las pestañas abres Debian directamente, y en *Configuración → Inicio* puedes dejarlo como perfil predeterminado.

## Dónde guardar tus proyectos

**Dentro de Linux, no en `C:\`.** Trabaja en tu carpeta de Linux (`~`, por ejemplo `~/proyectos`): es mucho más rápido y evita problemas de permisos y de fin de línea.

```bash
mkdir -p ~/proyectos && cd ~/proyectos
```

Para ver esos archivos desde Windows:

```bash
explorer.exe .
```

También aparecen en el Explorador de archivos, en la sección «Linux».

## Comandos útiles

| Comando (en PowerShell) | Para qué |
|---|---|
| `wsl` | Abrir la distribución predeterminada |
| `wsl --shutdown` | Apagar WSL por completo (útil si algo se traba) |
| `wsl --update` | Actualizar WSL |
| `wsl --list --verbose` | Ver distribuciones instaladas y su versión |

## Siguiente paso

[Git y GitHub para empezar](Git-y-GitHub)
