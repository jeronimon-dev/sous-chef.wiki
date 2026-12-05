# Installation

Sous Chef works on iPhone, iPad, Android and desktop. It needs Obsidian 1.5.0 or later.

## From Community plugins

Sous Chef is in the [Obsidian Community directory](https://community.obsidian.md/plugins/sous-chef).

1. Open **Settings → Community plugins** and turn off *Restricted mode* if it's on.
2. Select **Browse**, search for **Sous Chef** and select **Install**.
3. Select **Enable**.

You can also open [its page in the directory](https://community.obsidian.md/plugins/sous-chef) and choose *Add to Obsidian*.

## Manual installation

To try a specific version:

1. Go to the [latest release](https://github.com/jeronimon-dev/sous-chef/releases/latest) and download `main.js`, `manifest.json` and `styles.css`.
2. In your vault, create the folder `.obsidian/plugins/sous-chef/` and put the three files in it.
   - On iPhone and iPad, the `.obsidian` folder is hidden in the Files app. The easiest way is to copy the files from a computer to a vault that syncs to the device (iCloud, Obsidian Sync, etc.).
3. Restart Obsidian, open **Settings → Community plugins** and enable **Sous Chef**.

## Updating

Updates from Community plugins are installed from **Settings → Community plugins → Check for updates**. For a manual installation, replace the three files and restart Obsidian.

## Where recipes live

Keep your recipes in a folder named **`Recipes`** or **`Recetas`** at the root of the vault (subfolders are fine). The format check only looks there, and *New recipe* creates notes there (`Recipes` in English, `Recetas` in Spanish). The cooking view itself works with any note, wherever it is. See [[Recipe format#where-to-keep-recipes|Where to keep recipes]].
