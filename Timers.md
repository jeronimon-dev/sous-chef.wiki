# Timers

Sous Chef creates a timer button for every step that contains a **marked time**. There is nothing to configure: the recipe text is the configuration.

## Marking a time

There are two ways:

1. **Time in bold**, with nothing else inside the bold:

   ```markdown
   - Bake at 200 ºC for **35-40 min**
   ```

2. **Thermomix notation** in parentheses, with `speed` or `vel.` after a slash. The time is detected automatically:

   ```markdown
   - Sauté (18-20 min / speed 1 / Varoma).
   - Sofreír (18-20 min. / vel. cuchara / Varoma).
   ```

| ❌ No timer | ✅ Timer |
|---|---|
| `Bake for 35-40 minutes` | `Bake for **35-40 min**` |
| `Rest 1 hour` | `Rest **1 hour**` |
| `Bake for **35-40 min at 180 ºC**` | `Bake at 180 ºC for **35-40 min**` |

## Units

| Unit | Also accepted |
|---|---|
| `s` | `sec`, `second`, `seconds`, `seg`, `segundo`, `segundos` |
| `min` | `mins`, `minute`, `minutes`, `minuto`, `minutos` |
| `h` | `hr`, `hrs`, `hour`, `hours`, `hora`, `horas` |

- A trailing dot is optional: `min` and `min.` both work.
- Units can be combined: `**1 h 30 min**`, `**1 hour and 30 minutes**`, `**1 h. y 30 min.**`.
- Decimals use a comma or a dot: `**1,5 h.**`.
- Times **under 20 seconds** don't create a timer. Short Thermomix steps such as `(10 sec / speed 9 / N/A)` are left alone.

## Ranges

With a range such as `**35-40 min**`:

1. The timer starts with the **minimum** (35 min.).
2. When it rings, it offers **+5 min** to reach the maximum, as well as **+1 min**

## While cooking

- Start a timer from the button on its step. The button then shows the countdown.
- Running timers stay in a bar at the top of the cooking view while you move between steps.
- Several timers can run at once.
- Each timer can be **paused**, **extended by a minute** or **cancelled**.
- When a timer finishes, it turns red, flashes and beeps every few seconds until you stop it. A notice also appears.
- The **Stop the alarms** command stops every ringing timer at once.

The countdown is based on the end time, so it stays correct if Obsidian goes to the background. See [[Troubleshooting]] for what happens when the app is closed.

## Sound

- On iPhone and iPad, sound can only start after you tap something. Starting a timer counts, so this is handled for you.
- On Android, phones also vibrate when a timer rings.
