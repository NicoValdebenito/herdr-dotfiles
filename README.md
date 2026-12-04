# herdr-dotfiles

Mi configuración de Herdr: un layout, algunos mods retocados y las skills que uso con mis agentes. La tengo aquí para llevarla de un computador a otro, y por si a alguien le sirve.

La idea general: Herdr tal como viene, pero con la barra lateral de [Herdr T3](https://github.com/JinJieBeWater/herdr-t3) (que se ve mejor) y unos cuantos arreglos que me faltaban en el día a día.

## Qué cambia respecto a Herdr normal

**Barra lateral con estilo T3, pero quieta.**
Arriba van las tarjetas del Inbox de T3 (proyecto, título, rama, hace cuánto) y abajo la lista de agentes. A diferencia de T3, las tarjetas siguen el orden de tus espacios y no saltan de lugar cuando un agente empieza a trabajar. Si un espacio tiene varios agentes, se agrupan en una carpeta que puedes plegar y desplegar.

**Editar archivos sin salir de Herdr.**
El panel Files abre los archivos de texto y código en un editor. Guardas con `⌘S` / `Ctrl+S` o con el botón *Guardar*. Si el archivo cambió en disco mientras lo tenías abierto (un agente lo tocó, por ejemplo), no lo pisa: te avisa.

**Ajuste de línea (wrap).**
Tanto en Files como en Changes hay un botón *Wrap* (o `Alt+Z`, como en VS Code) para que las líneas largas bajen en vez de cortarse.

**Más opciones al hacer clic derecho en una pestaña.**
- *Split right* / *Split down*: divide la pestaña con una terminal nueva.
- *Move next to "…"*: lleva las terminales de esa pestaña al lado de otra pestaña, sin reiniciarlas. Lo que esté corriendo (un agente, un servidor) sigue igual.

Para cerrar solo una mitad de un split: clic derecho dentro de esa terminal → *Close pane* (o `⌘⇧W`). `⌘W` cierra la pestaña entera.

**SkillsGate** en la barra superior, para activar y desactivar skills (solo macOS y Linux).

## Instalación

1. Instala Herdr y ábrelo una vez.
2. Clona este repo:
   ```sh
   git clone https://github.com/NicoValdebenito/herdr-dotfiles.git
   ```
3. Abre un agente dentro de Herdr (Claude Code, Codex…) en la carpeta del repo y pégale esto:
   ```text
   Read this Herdr's AGENTS.md (in its config folder), then install my Herdr config from this cloned repo (herdr-dotfiles), following its README "Instructions for the agent".
   ```

El agente copia todo sin pisar lo que ya tengas: si algo choca, te pregunta. Al final cambia al layout `my-main`. Para volver al de siempre, `Ctrl+Shift+L`.

**En Windows** funciona casi todo. SkillsGate no (necesita `sh`), así que el agente lo omite. Los atajos con `⌘` del Mac no se copian; guardar es `Ctrl+S` y wrap es `Alt+Z`.

**Para actualizar**, haz `git pull` y repite el paso 3.

## Qué hay en el repo

| Carpeta | Qué es |
| --- | --- |
| `herdr-app/layouts/my-main.json` | El layout: el `main` de Herdr con la barra lateral de T3 y SkillsGate. |
| `herdr-app/mods/my-files` | Panel Files con editor y wrap. |
| `herdr-app/mods/my-changes` | Panel Changes con wrap. |
| `herdr-app/mods/my-menu`, `my-tabs` | Menú de clic derecho y barra de pestañas, con split y "Move next to". |
| `herdr-app/mods/t3-*` | Lo mínimo de Herdr T3 para la barra lateral. `t3-inbox` está modificado (orden fijo, carpetas por espacio, sin sección *Working*). |
| `herdr-app/mods/skillsgate` | [SkillsGate](https://github.com/skillsgate/skillsgate/tree/main/herdr/skillsgate). |
| `herdr-app/keys-merge.json` | Los atajos de esos mods y del layout (solo eso, no los globales). |
| `agents/skills` | Skills para agentes que uso a diario (ver créditos abajo). |

Los mods `my-*` son copias de los que trae Herdr, así que las versiones nuevas de Herdr no los actualizan solas.

## Créditos y licencias

Casi nada de esto es mío desde cero. Las licencias completas están en [`licenses/`](licenses).

- **[Herdr T3](https://github.com/JinJieBeWater/herdr-t3)**, de JinJieBeWater (Apache-2.0): los mods `t3-*`. `t3-inbox/row-model.js`, `main.js` y `list-view.js` tienen cambios míos.
- **[SkillsGate](https://github.com/skillsgate/skillsgate)** (MIT): el mod `skillsgate`.
- **[caveman](https://github.com/JuliusBrussee/caveman)**, de Julius Brussee (Apache-2.0): las skills `caveman*`, `cavecrew`, `investigate-first`, `lean-build`, `migration`, `safe-refactor`, `surgical-patch` y `verify-and-stop`.
- **[taste-skill](https://github.com/Leonxlnx/taste-skill)**, de Leonxlnx (MIT): `brandkit`, `design-taste-frontend*`, `full-output-enforcement`, `gpt-taste`, `high-end-visual-design`, `image-to-code`, `imagegen-frontend-*`, `industrial-brutalist-ui`, `minimalist-ui`, `redesign-existing-projects` y `stitch-design-taste`.
- **[vercel-labs/skills](https://github.com/vercel-labs/skills)** (MIT): `find-skills`.
- Los mods `my-*` parten de los mods que vienen con **Herdr**.

---

## Instructions for the agent

The repo mirrors Herdr's config folder in `herdr-app/` and the skills store in `agents/`.

1. **Layouts:** copy `herdr-app/layouts/*` into the config folder's `layouts/`. Never overwrite: if a name is taken, ask first.
2. **Mods:** copy each folder in `herdr-app/mods/` into `mods/`. Same rule on names. Run `herdr-app check` on each one.
3. **Keys:** `herdr-app/keys-merge.json` holds only layout and mod sections. Merge them into the person's `keys.json`. Do not add macOS `global`/`terminal` keys. Ask before replacing a key they already use. `mod:my-files` has both `cmd-s` and `ctrl-s`.
4. **Settings:** `herdr-app/settings.json` is small (zoom, sounds, font options). Merge only if the person wants it.
5. **SkillsGate** (`skillsgate` mod and the `skillsgate-toggle` / `skillsgate-panel` nodes in `my-main`) needs a POSIX `sh`. On Windows, skip the mod and remove those two nodes from the copied layout, keeping every other node.
6. **Skills:** copy each folder in `agents/skills/` into `~/.agents/skills/` (skip names that already exist) and `agents/.skill-lock.json` to `~/.agents/.skill-lock.json` if none exists. To make a coding tool use them, link or copy them into its skills folder (Claude Code: `~/.claude/skills`).
7. Switch to the layout: `herdr-app do layout.switch '{"name":"my-main"}'`.
