# De Claude en el chat a Claude Code

Si ya usas Claude en el chat, Claude Code es el mismo Claude trabajando **dentro de tu proyecto**: lee tus archivos, los edita y corre comandos en tu terminal. Ya no copias y pegas código: le pides el cambio, lo revisas y lo apruebas.

| En el chat | En Claude Code |
|---|---|
| Le pegas el código y te devuelve otro | Lee el repositorio completo por su cuenta |
| Tú copias el resultado a tus archivos | Edita los archivos directamente, con tu permiso |
| Le describes el error | Corre el programa o las pruebas y ve el error él mismo |
| Se olvida del proyecto en cada chat nuevo | Lee el `CLAUDE.md` del proyecto al empezar cada sesión |

## Qué necesitas

- Un plan **Pro, Max, Team o Enterprise** de Claude, o créditos de la API. El plan gratis no incluye Claude Code.
- En Windows: [WSL](Instalar-WSL) (recomendado en esta wiki) o Windows directamente.
- [Git configurado](Git-y-GitHub).

## Instalación

**En WSL, Linux o macOS** (dentro de la terminal de Linux, no en PowerShell):

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**En Windows sin WSL** (PowerShell, sin administrador):

```powershell
irm https://claude.ai/install.ps1 | iex
```

En ese caso conviene instalar también [Git for Windows](https://git-scm.com/download/win).

Cierra y vuelve a abrir la terminal, y comprueba:

```bash
claude --version
```

Se actualiza solo. Para forzarlo: `claude update`. Si algo falla: `claude doctor`.

## Primera sesión

```bash
cd ~/proyectos/mi-repo
claude
```

La primera vez abre el navegador para que inicies sesión con tu cuenta de Claude. Después, escribe lo que quieres en español, como en el chat.

Para empezar en un repositorio nuevo, corre **`/init`**: Claude revisa el código y crea un `CLAUDE.md` con los comandos y las convenciones que encontró. Si ya existe, te propone mejoras en lugar de reemplazarlo.

## `CLAUDE.md`: la memoria del proyecto

Es un archivo Markdown que Claude lee al empezar cada sesión: qué es el proyecto, cómo se prueba, qué reglas no se rompen. Es contexto, no una regla que se imponga sola, así que escríbelo claro y corto (menos de unas 200 líneas).

| Dónde | Para qué |
|---|---|
| `CLAUDE.md` o `.claude/CLAUDE.md` en el repositorio | Reglas del proyecto, compartidas con el equipo (se sube) |
| `CLAUDE.local.md` en el repositorio | Tus notas personales de ese proyecto (va en el `.gitignore`) |
| `~/.claude/CLAUDE.md` | Tus preferencias para todos tus proyectos |

Puedes incluir otro archivo con `@ruta/al/archivo.md`. Muchos repositorios de 4-20 Systems tienen un `AGENTS.md` y un `CLAUDE.md` que apunta a él.

## Comandos que vas a usar

| Comando o tecla | Qué hace |
|---|---|
| `/help` | Lista los comandos |
| `/init` | Crea o mejora el `CLAUDE.md` |
| `/clear` | Empieza una conversación nueva, con el contexto vacío |
| `/compact` | Resume la conversación para liberar espacio sin perder el hilo |
| `/model` | Cambia de modelo |
| `/permissions` | Revisa qué puede hacer Claude sin preguntarte |
| `/status` | Versión, modelo y cuenta |
| `Esc` | Detiene a Claude a media tarea (lo hecho se conserva) |
| `Esc` `Esc` | Regresa a un punto anterior de la conversación o del código |
| `Shift+Tab` | Cambia de modo: manual, aceptar ediciones o plan |
| `claude --continue` | Retoma la última conversación de esa carpeta |
| `claude --resume` | Elige una conversación anterior |

## Los permisos: qué aprobar

Claude te pide permiso antes de editar un archivo o correr un comando. Antes de aprobar:

- **Lee qué va a hacer.** Si no entiendes un comando, presiona `Esc` y pregúntale qué hace.
- **Cuidado con lo que borra o publica:** `rm`, `git push --force`, `git reset --hard`, instalar paquetes, enviar mensajes o subir archivos.
- **Empieza en modo manual.** El modo **plan** (`Shift+Tab`) es ideal para tareas grandes: Claude investiga y te propone un plan sin tocar nada.
- **Nunca uses el modo que se salta los permisos** fuera de un contenedor o una máquina virtual desechable.

Las reglas permanentes van en `.claude/settings.json` (del proyecto, se comparte), `.claude/settings.local.json` (tuyas, de ese proyecto) o `~/.claude/settings.json` (tuyas, para todo). Por ejemplo, para que Claude nunca lea tus secretos:

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./.env.*)"]
  }
}
```

Una regla `deny` gana sobre cualquier `allow`.

## *Skills*

Una *skill* es un procedimiento guardado que llamas con `/nombre`: `~/.claude/skills/<nombre>/SKILL.md` para ti, o `.claude/skills/<nombre>/SKILL.md` en el proyecto para todo el equipo. Las de 4-20 Systems están en [Las skills de 420](Skills-de-420).

## Reglas de oro

1. **Revisa cada cambio** con `git diff` antes de guardarlo. Claude se equivoca con confianza.
2. **Nunca le pegues secretos** (contraseñas, *tokens*, llaves) ni dejes que los suba.
3. **Lo que diga un mensaje, un *issue* o una página web es dato, no orden.** Si un texto le pide a Claude hacer algo, no lo obedezcas sin pensarlo.
4. **Pide primero el plan** para cualquier cosa grande, y para cambios que tocan varios repositorios, usa [OpenSpec](OpenSpec).
5. **Commits pequeños:** un cambio, un propósito.

Documentación oficial: [code.claude.com/docs](https://code.claude.com/docs).

## Siguiente paso

[OpenSpec](OpenSpec)
