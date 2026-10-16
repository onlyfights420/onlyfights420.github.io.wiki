# Git y GitHub para empezar

Git guarda el historial de cada cambio; GitHub es donde vive el repositorio compartido. Con Claude Code vas a usar los dos todo el tiempo: Claude hace los cambios, tú los revisas y los subes.

## 1. Configura tu identidad

Usa el nombre y el correo de tu cuenta de GitHub:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"
git config --global init.defaultBranch main
```

## 2. Crea tu llave SSH

La llave SSH te identifica ante GitHub sin contraseña. Es **tuya**: no la compartas ni la copies a otra persona.

```bash
ssh-keygen -t ed25519 -C "tu-correo@ejemplo.com"
```

Acepta la ruta que propone (`~/.ssh/id_ed25519`) y ponle una frase de contraseña. Luego muestra la parte **pública**:

```bash
cat ~/.ssh/id_ed25519.pub
```

Cópiala y agrégala en GitHub: *Settings → SSH and GPG keys → New SSH key*. El archivo sin `.pub` es la llave privada: nunca sale de tu máquina.

Comprueba que funciona:

```bash
ssh -T git@github.com
```

Debe saludarte con tu usuario.

## 3. Clona un repositorio

Siempre con la dirección SSH (`git@github.com:…`), no la HTTPS:

```bash
cd ~/proyectos
git clone git@github.com:onlyfights420/onlyfights420.github.io.git
cd onlyfights420.github.io
```

## 4. El flujo de un cambio

```bash
git switch -c docs/mi-cambio      # rama nueva desde main
# … haces el cambio (o se lo pides a Claude Code) …
git status                         # qué cambió
git diff                           # revisa cada línea antes de guardar
git add archivo.md
git commit -m "docs: describe what changed"
git push -u origin docs/mi-cambio
```

Después abre el *pull request* (PR) en GitHub; la página te muestra un botón al hacer *push*.

## 5. Cómo se integra un PR

En los repositorios de 4-20 Systems los PR se integran con **Rebase and merge**, nunca con *Squash and merge*: así cada *commit* conserva su mensaje, su autor y la línea `Co-Authored-By` del agente que ayudó.

## Reglas de oro

- **Lee el `git diff` antes de cada *commit*.** Si no entiendes un cambio, pregúntale a Claude qué hace antes de guardarlo.
- **Nunca subas secretos:** contraseñas, *tokens*, llaves privadas, archivos `.env`. Si se te escapa uno, avisa y regenéralo aunque borres el *commit*: el historial lo guarda.
- **Revisa si el repositorio es público o privado** antes del primer *push*.

## Siguiente paso

[De Claude en el chat a Claude Code](Claude-Code)
