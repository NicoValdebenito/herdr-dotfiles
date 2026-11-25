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
3. **Keys:** `herdr-app/keys-merge.json` holds only layout and mod sections. Merge them into the person's `keys.json`. Do NOT copy the macOS `global`/`terminal` keys (they are not in this file on purpose). Ask before replacing a key they already use. On Windows/Linux, `cmd-*` keys may not fire: the `layout:herdr-t3` section already has `ctrl-alt` alternatives; `mod:t3-files` has `ctrl-s` to save.
4. **Settings:** `herdr-app/settings.json` is small (zoom, sounds, font options). Merge only if the person wants it.
5. **Review panel** (`review` + `pulls-review` mods) needs `jin.review` on PATH: `npm install -g jin.review`. Herdr must see it on its own PATH (on macOS with nvm it had to be linked into `~/.local/bin`).
6. **SkillsGate** (`skillsgate` mod and the `skillsgate-toggle` / `skillsgate-panel` nodes in both layouts) needs a POSIX `sh`, so it does not support Windows. On Windows, skip the mod and remove those two nodes from the copied layouts, keeping every other node.
7. **Skills:** copy each folder in `agents/skills/` into `~/.agents/skills/` (skip names that already exist) and `agents/.skill-lock.json` to `~/.agents/.skill-lock.json` if none exists. To make a coding tool use them, link or copy them into its skills folder (Claude Code: `~/.claude/skills`).
8. Switch to the layout: `herdr-app do layout.switch '{"name":"herdr-t3"}'`. `ctrl-shift-l` switches layouts.

## Qué hay

- `layouts/herdr-t3.json`: [Herdr T3](https://github.com/JinJieBeWater/herdr-t3) con SkillsGate, Review y la barra de estado (rama de git) visibles.
- `layouts/my-main.json`: el layout `main` de Herdr con SkillsGate.
- `mods/t3-*`: los mods de Herdr T3 (Apache-2.0). `t3-files` tiene un cambio propio: se puede editar y guardar archivos locales (`cmd-s` / `ctrl-s`).
- `mods/review`, `mods/pulls-review`: el extra Review de Herdr T3 (árbol de cambios de git).
- `mods/skillsgate`: [SkillsGate](https://github.com/skillsgate/skillsgate/tree/main/herdr/skillsgate) (solo macOS y Linux).
- `mods/my-files`: copia del mod Files de Herdr.
- `agents/skills`: mis skills compartidas.

## Actualizar

En la Mac, vuelve a copiar los archivos cambiados a este repo, haz commit y push; en el otro computador, `git pull` y repite la instalación.
