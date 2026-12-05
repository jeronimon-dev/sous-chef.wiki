# Format check

The **Check the format of all recipes** command reviews your recipes and opens a list of the ones that need attention, with the reason for each. Select a recipe's name to open it.

**Check the format of the current recipe** does the same for the open note.

## Which notes are checked

- Notes in the `Recipes` and `Recetas` folders, subfolders included. Sous Chef doesn't go through the rest of your vault.
- To check a recipe kept elsewhere, open it and use **Check the format of the current recipe**.

Skipped:

- Notes tagged `reference` or `referencia` (reference notes that aren't recipes).
- Notes with *draft*, *borrador* or *pasar a limpio* in their name.
- The `_templates` folder.

## What it checks

| Check | Example message |
|---|---|
| Properties present | *No frontmatter (tags and servings).* |
| Recipe type tag | *Missing the type tag (recipe/main, recipe/dessert…).* |
| Known recipe type | *Unknown recipe type: “recipe/”.* |
| Servings | *Missing the number of servings.* |
| Required sections | *Missing the “# Instructions” section (required).* |
| Empty sections | *The “# Ingredients” section is empty.* |
| Unmarked times | *Step 4: “40 minutes” isn't in bold, so it won't get a timer.* |
| Thermomix notation | *Step 2: use “N/A” instead of “0 ºC”…* or *…incomplete Thermomix notation…* |
| Blank lines | *Missing a blank line before “# Notes”.* |

Messages appear in Obsidian's language (English or Spanish).

The blank-line rule is: one blank line **before** each heading and none **after** it. Two headings in a row (`# Ingredients` followed by `## Soup`) are fine.

The format check never changes your notes. It only reports.
