# Troubleshooting

## The cooking view says something is missing

The note needs an `# Ingredientes` section and a `# Preparación` section, each with at least one list item. See [[Recipe format]]. Empty template bullets (`- `) don't count.

## A step has no timer button

- Check that the time is in bold **on its own**: `**35 min**`, not `**35 min at 180 ºC**`.
- Check the unit: `min.`, `h.`, `s.` or the full word. See [[Timers]].
- Times under 20 seconds never get a timer.
- Run the [[Format check]]: it lists times that aren't marked.

## The screen turns off

- Look at the icon in the top-right corner. If it shows a **moon**, tap it to try again.
- Low Power Mode (iPhone) or battery saver (Android) can override it on some devices.
- The screen only stays on while the cooking view is open and Obsidian is in the foreground.

## I didn't hear the timer

- **Obsidian must be open**. Plugins can't send system notifications, so timers can't ring while the app is closed or in the background. The countdown keeps the right time: when you come back you'll see the timer finished.
- Check the device volume.
- On iPhone and iPad, sound starts only after a tap. Starting a timer from its button is enough; a timer started before restarting Obsidian may need a tap on the screen.

## Buttons are hidden behind Obsidian's bottom bar

Update to the latest version of Sous Chef. If it still happens, open an issue with your device, OS version and Obsidian version.

## Known limitations

- **No alerts with Obsidian closed**: see above.
- **No vibration on iPhone and iPad**: iOS doesn't allow it from Obsidian. Android phones do vibrate.
- **Progress isn't saved between sessions**: the current step and ticked ingredients are remembered until Obsidian restarts.
- **Interface language**: Sous Chef uses Obsidian's language (Spanish, or English for any other language). Change it in *Settings → General → Language* and reload Obsidian.

## Reporting a problem

Open an [issue](https://github.com/jeronimon-dev/sous-chef/issues) with:

- your device and OS version (for example, iPhone 15 with iOS 26.1);
- your Obsidian version (**Settings → About**);
- the recipe that causes the problem, or the part of it that matters.
