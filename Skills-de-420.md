# Las *skills* de 420

Una *skill* es un procedimiento que Claude Code sigue paso a paso cuando la llamas con `/nombre`. En 4-20 Systems usamos tres:

| *Skill* | Qué hace |
|---|---|
| `/changelogger` | Agrega la entrada del día al `CHANGELOG.md`, en el idioma del repositorio y con fecha de Ciudad de México |
| `/commit` | Valida tu identidad y que el CHANGELOG esté al día, y hace *commits* atómicos en inglés con la línea `Co-Authored-By` del agente |
| `/mr` | *Merge requests* de GitLab; base del futuro `/pr` para GitHub |

## El flujo diario

1. Haces el cambio con Claude Code.
2. `/changelogger`: anota qué cambió.
3. `/commit`: guarda los cambios en *commits* ordenados y los sube.
4. Abres el PR, que se integra con **Rebase and merge**.

## Instalación (colaboradores)

El repositorio `onlyfights420/skills` es privado: pide acceso si colaboras en algún proyecto. Ya con acceso:

```bash
git clone git@github.com:onlyfights420/skills.git ~/skills
cp ~/skills/.env.example ~/skills/.env
chmod 600 ~/skills/.env
nano ~/skills/.env        # tu nombre, tu correo de GitHub y la ruta de tu llave SSH
~/skills/scripts/sync_global.sh
```

El *script* instala las *skills* para Claude Code. Para actualizar: `git -C ~/skills pull` y vuelve a correrlo.

Tu `~/skills/.env` es personal: nunca lo subas ni lo compartas.
