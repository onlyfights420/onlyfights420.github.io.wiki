# OpenSpec

[OpenSpec](https://github.com/Fission-AI/OpenSpec) agrega una capa de especificaciones antes del código: primero acuerdas con el agente **qué** hay que construir (una propuesta con requisitos y escenarios), y solo después lo implementa. Sin eso, los requisitos viven en el historial del chat y el resultado es impredecible.

## Instalación

Necesitas Node.js 20.19 o posterior. En WSL o Linux, lo más sencillo es [nvm](https://github.com/nvm-sh/nvm):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
# cierra y vuelve a abrir la terminal
nvm install --lts
node --version
```

Luego OpenSpec:

```bash
npm install -g @fission-ai/openspec@latest
openspec --version
```

Para actualizarlo, el mismo `npm install -g @fission-ai/openspec@latest` y, dentro de cada proyecto, `openspec update`.

## Activarlo en un repositorio: `openspec init`

Dentro del repositorio:

```bash
cd ~/proyectos/mi-repo
openspec init
```

Te pregunta con qué herramientas trabajas; elige **Claude Code**. Crea:

| Qué | Dónde |
|---|---|
| Especificaciones vigentes | `openspec/specs/<capacidad>/spec.md` |
| Cambios en curso | `openspec/changes/<cambio>/` |
| Contexto e idioma del proyecto | `openspec/config.yaml` |
| Los comandos `/opsx:*` para Claude Code | `.claude/` |

En `openspec/config.yaml`, la sección `context` le dice al agente el idioma y las convenciones. Por ejemplo, para escribir en español sin romper el formato:

```yaml
context: |
  Write every artifact in Spanish (Mexico); keep OpenSpec structural headings
  and the SHALL/MUST and WHEN/THEN keywords in English.
```

## El flujo

En Claude Code, dentro del repositorio:

1. **`/opsx:explore`** (opcional): para pensar en voz alta con el agente cuando todavía no sabes bien qué quieres. No escribe nada.
2. **`/opsx:propose <lo que quieres>`**: crea el cambio con su propuesta, los deltas de las *specs*, el diseño y las tareas. **Léelo y corrígelo** antes de seguir: es el momento barato de cambiar de opinión.
3. **`/opsx:apply`**: implementa las tareas una por una. Una tarea se palomea solo cuando quedó probada.
4. **`/opsx:archive`**: cuando todo está hecho, pasa los deltas a `openspec/specs/` y archiva el cambio.

Desde la terminal también puedes revisar:

```bash
openspec list                         # cambios en curso
openspec validate <cambio> --strict   # que el cambio esté bien formado
openspec show <cambio>
```

## El *store* de 4-20 Systems

Lo que cruza varios repositorios (por ejemplo, la API entre RetaBot y el grabador) vive en un *store*: un repositorio solo de *specs*, con id `onlyfights420`. Si eres colaborador:

```bash
git clone git@github.com:onlyfights420/specs.git ~/proyectos/specs
openspec store register ~/proyectos/specs
openspec store doctor onlyfights420
```

Y en cada comando, desde cualquier repositorio, agregas `--store onlyfights420`; con los `/opsx:*` basta con nombrar el *store* en tu mensaje.

**Regla práctica:** si el cambio solo toca un repositorio, va en el `openspec/` de ese repositorio; si toca varios, va en el *store*.

## Siguiente paso

[Las skills de 420](Skills-de-420)
