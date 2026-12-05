# Format check

The **Revisar el formato de las recetas** command reviews your recipes and opens a list of the ones that need attention, with the reason for each. Select a recipe's name to open it.

**Revisar el formato de la receta actual** does the same for the open note.

## Which notes are checked

- Notes in the `Recetas` folder.
- Notes anywhere with a `receta/…` tag.

Skipped:

- Notes tagged `referencia` (reference notes that aren't recipes).
- Notes with *borrador* or *pasar a limpio* in their name (drafts).
- The `_templates` folder.

## What it checks

| Check | Example message |
|---|---|
| Properties present | *No tiene frontmatter (tags y comensales).* |
| Recipe type tag | *Falta el tag de tipo (receta/principal, receta/postre…).* |
| Known recipe type | *Tipo de receta desconocido: «receta/».* |
| Servings | *Falta el número de comensales.* |
| Required sections | *Falta la sección «# Preparación» (obligatoria).* |
| Empty sections | *La sección «# Ingredientes» está vacía.* |
| Unmarked times | *Paso 4: «40 minutos» no está en negrita, así que no tendrá temporizador.* |
| Thermomix notation | *Paso 2: usar «N/A» en vez de «0 ºC»…* or *…notación Thermomix incompleta…* |
| Blank lines | *Falta una línea en blanco antes de «# Notas».* |

The blank-line rule is: one blank line **before** each heading and none **after** it. Two headings in a row (`# Ingredientes` followed by `## Crema`) are fine.

The format check never changes your notes. It only reports.
