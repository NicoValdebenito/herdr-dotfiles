# herdr-dotfiles

Mi configuración de Herdr (layouts, mods y atajos) y mis skills de agentes, para llevarla a otro computador.

## Instalar en otro computador

Clona el repo y pega esto en un agente dentro de Herdr:

```text
Read ~/.config/herdr-app/AGENTS.md (or this Herdr's AGENTS.md wherever its config folder is), then install my Herdr config from this cloned repo (herdr-dotfiles), following its README "Instructions for the agent".
```

## Instructions for the agent

The repo mirrors Herdr's config folder in `herdr-app/` and the skills store in `agents/`.

1. **Layouts:** copy `herdr-app/layouts/*` into the config folder's `layouts/`. Never overwrite: if a name is taken, ask first.
2. **Mods:** copy each folder in `herdr-app/mods/` into `mods/`. Same rule on names. Run `herdr-app check` on each one.
3. **Keys:** `herdr-app/keys-merge.json` holds only layout and mod sections. Merge them into the person's `keys.json`. Do NOT copy the macOS `global`/`terminal` keys (they are not in this file on purpose). Ask before replacing a key they already use. On Windows/Linux, `cmd-*` keys may not fire: `mod:my-files` saves with `cmd-s`; add a `ctrl-s` alternative there.
4. **Settings:** `herdr-app/settings.json` is small (zoom, sounds, font options). Merge only if the person wants it.
5. **SkillsGate** (`skillsgate` mod and the `skillsgate-toggle` / `skillsgate-panel` nodes in `my-main`) needs a POSIX `sh`, so it does not support Windows. On Windows, skip the mod and remove those two nodes from the copied layout, keeping every other node.
6. **Skills:** copy each folder in `agents/skills/` into `~/.agents/skills/` (skip names that already exist) and `agents/.skill-lock.json` to `~/.agents/.skill-lock.json` if none exists. To make a coding tool use them, link or copy them into its skills folder (Claude Code: `~/.claude/skills`).
7. Switch to the layout: `herdr-app do layout.switch '{"name":"my-main"}'`. `ctrl-shift-l` switches layouts.

## Qué hay

- `layouts/my-main.json`: el layout `main` de Herdr con SkillsGate, y la barra lateral (Inbox arriba, agentes abajo) con los mods de [Herdr T3](https://github.com/JinJieBeWater/herdr-t3) (Apache-2.0).
- `mods/my-files`: copia del mod Files de Herdr, con cambio propio: los archivos locales se abren en un editor y se guardan con `cmd-s` o el botón "Guardar"; "Wrap" (`alt-z`) ajusta las líneas largas.
- `mods/my-changes`: copia del mod Changes de Herdr, con botón "Wrap" (`alt-z` con el panel enfocado) para ajustar las líneas largas del diff al ancho del panel.
- `mods/my-menu`, `my-tabs`: copias del menú y la barra de pestañas de Herdr; el clic derecho en una pestaña agrega "Split right", "Split down" y "Move next to …" (mueve las terminales de esa pestaña, sin reiniciarlas, al lado de otra: `terminal.park` + `terminal.keep`).
- `mods/t3-inbox` (arriba) y `t3-agents` (abajo): las tarjetas del Inbox y la lista de agentes de T3. Cambio propio en `t3-inbox` (`row-model.js`): orden fijo por espacio como Herdr normal y sin la sección Working, así una tarjeta no se mueve cuando su agente empieza (sus checks `check-inbox.cjs` de Working ya no aplican). `t3-menu` y `t3-new-menu` dan sus menús (clic derecho, nuevo espacio, posponer); `t3-tabs` va como nodo flotante oculto (`part: keys`) que atiende los comandos de esos menús (fijar, posponer, nueva pestaña).
- `mods/skillsgate`: [SkillsGate](https://github.com/skillsgate/skillsgate/tree/main/herdr/skillsgate) (solo macOS y Linux).
- `agents/skills`: mis skills compartidas.

## Actualizar

En la Mac, vuelve a copiar los archivos cambiados a este repo, haz commit y push; en el otro computador, `git pull` y repite la instalación.
