# Recipe format

A recipe is a normal Markdown note. Sous Chef only needs **two sections**, each with a list.

```markdown
---
tags:
  - recipe/soup
servings: 4
---

# Ingredients
## Soup
- 1 onion
- 800 g pumpkin, peeled and diced
- 500 ml vegetable stock

## To serve
- 100 ml cooking cream

# Instructions
- Chop the **1 onion** (5 sec / speed 5 / N/A).
- Add the **800 g pumpkin** and the **500 ml vegetable stock**, and cook (25 min / speed 1 / 100 ºC).
- Let it rest **2-3 min** and serve with the **100 ml cooking cream**.

# Notes
- Freezes well without the cream.
```

[Download this example](https://jeronimon-dev.github.io/sous-chef/example-recipe.md) and put it in your `Recipes` folder to try Sous Chef. There's also a [Spanish version](https://jeronimon-dev.github.io/sous-chef/receta-de-ejemplo.md).

Recipes can be written in English or Spanish, whatever the language of the interface.

## Where to keep recipes

Put them in a folder named **`Recipes`** or **`Recetas`** at the root of the vault. Subfolders are fine (`Recipes/Desserts/…`).

- The **cooking view** works with any note, wherever it is.
- The **format check** for all recipes only looks inside those two folders.
- **New recipe** creates its notes there (`Recipes` in English, `Recetas` in Spanish).

## Sections

| Section | Required | What it becomes |
|---|---|---|
| `# Ingredients` | **Yes** | The first card, with a checkbox per ingredient. |
| `# Instructions` | **Yes** | One card per list item. |
| `# Notes` | No | Shown on the last card. |

- Section headings must be level-1 headings (`#`).
- Accepted headings, case and accents ignored:
  - Ingredients: `Ingredientes`, `Ingredients`
  - Steps: `Preparación`, `Elaboración`, `Instrucciones`, `Pasos`, `Instructions`, `Method`, `Directions`
  - Notes: `Notas`, `Notes`
- If a required section is missing or empty, the cooking view tells you what's missing instead of starting.

## Ingredients

- Each list item is one ingredient. Markdown formatting is kept.
- Group ingredients with level-2 headings (`## Dough`, `## Filling`). Each group gets its own title on the card.
- A line ending in a colon (`For the dough:`) also starts a group.

## Steps

- **Each top-level list item is one card.**
- Indented lines and sub-items stay with their step.
- Level-2 headings inside the section label the steps that follow (for example, `## Day 1`).
- If the section has no list at all, each paragraph becomes a step.
- Images embedded in a step (`![[photo.jpg]]`) are shown on its card.

## Properties (optional)

| Property | Use |
|---|---|
| `servings` (or `comensales`) | Number of servings, shown on the ingredients card. |
| `tags` with `recipe/<type>` (or `receta/<type>`) | Recipe type. Used by the [[Format check]]. |

Recipe types recognised by the format check:

- `recipe/…`: `main`, `dessert`, `soup`, `drink`, `sauce`, `breakfast`, `sweet`, `preserve`, `side`, `starter`, `snack`, `baking`.
- `receta/…`: `principal`, `postre`, `sopa`, `bebida`, `salsa`, `desayuno`, `dulce`, `conserva`, `guarnición`.

## Template

The **New recipe (from the template)** command creates `Recipes/New recipe.md` with this content:

```markdown
---
tags:
  - recipe/
servings:
---

# Ingredients
- 

# Instructions
- 

# Notes
```

With Obsidian in Spanish, it creates `Recetas/Nueva receta.md` with the Spanish headings (`Ingredientes`, `Preparación`, `Notas`), `receta/` and `comensales`.

You can also copy it into your templates folder and use it with the core *Templates* plugin or with *Templater*.

## Writing tips

- Repeat the quantity in each step and put it in bold: `Add the **22 g butter**`. You won't need to go back to the ingredient list while cooking.
- Keep one action per step. Short steps read better in large type.
- Mark every time that matters, so it gets a timer ([[Timers]]).
