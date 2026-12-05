# Recipe format

A recipe is a normal Markdown note. Sous Chef only needs **two sections**, each with a list.

```markdown
---
tags:
  - receta/sopa
comensales: 4
---

# Ingredientes
## Crema
- 1 cebolla
- 800 g. de calabaza pelada, en trozos
- 500 ml. de caldo de verduras

## Para servir
- 100 ml. de nata para cocinar

# Preparación
- Trocear la **1 cebolla** (5 s. / vel. 5 / N/A).
- Añadir los **800 g. de calabaza** y los **500 ml. de caldo de verduras**, y cocinar (25 min. / vel. 1 / 100 ºC).
- Dejar reposar **2-3 min.** y servir con los **100 ml. de nata**.

# Notas
- Se congela bien sin la nata.
```

[Download this example](https://jeronimon-dev.github.io/sous-chef/receta-de-ejemplo.md) and put it in your `Recetas` folder to try Sous Chef.

## Sections

| Section | Required | What it becomes |
|---|---|---|
| `# Ingredientes` | **Yes** | The first card, with a checkbox per ingredient. |
| `# Preparación` | **Yes** | One card per list item. |
| `# Notas` | No | Shown on the last card. |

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
| `comensales` | Number of servings, shown on the ingredients card. |
| `tags` with `receta/<type>` | Recipe type. Used by the [[Format check]]. |

Recipe types recognised by the format check: `principal`, `postre`, `sopa`, `bebida`, `salsa`, `desayuno`, `dulce`, `conserva`, `guarnición`.

## Template

The **Nueva receta (con la plantilla)** command creates `Recetas/Nueva receta.md` with this content:

```markdown
---
tags:
  - receta/
comensales:
---

# Ingredientes
- 

# Preparación
- 

# Notas
```

You can also copy it into your templates folder and use it with the core *Templates* plugin or with *Templater*.

## Writing tips

- Repeat the quantity in each step and put it in bold: `Add the **22 g. of butter**`. You won't need to go back to the ingredient list while cooking.
- Keep one action per step. Short steps read better in large type.
- Mark every time that matters, so it gets a timer ([[Timers]]).
