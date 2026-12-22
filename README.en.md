[简体中文](README.md) | **English**

# Aviation Photo Check Tools

A Photoshop UXP panel for aviation photo checking.

It brings viewer-style inspection tools into Photoshop so you can review a photo before export or submission.

©️ Photo credit by @Yushen1217
<img width="3420" height="2006" alt="3774feb6d6a1255582cc052cf3ffd413" src="https://github.com/user-attachments/assets/da66c4b2-ad0e-4c35-8aff-e8d00f2f25ad" />

<img width="1019" height="681" alt="96249584643c7df751aeb77e8db45e21" src="https://github.com/user-attachments/assets/85023173-bcf5-4fb1-a4c6-7bafa19c0979" />

<img width="1710" height="937" alt="image" src="https://github.com/user-attachments/assets/99c46f65-5d7c-44bf-8894-054764004efb" />

## Features

- `Spot Check`: per-channel histogram equalization preview for spotting dust and sensor marks.
- `Center Guide`: center composition guide.
- `Horizon Grid`: fine horizon grid.

The plugin is non-destructive. It reads a scaled RGB preview from the active Photoshop document and displays the processed result inside the panel; it does not write pixels back to the PSD.

Requires Photoshop `23.3.0` or newer. The plugin uses UXP manifest v5.

## Installation

Download the latest version from GitHub Releases.

Each release usually includes two package formats:

- `com.aviation-photo-viewer.photo-check-tools_PS.ccx`: for installation through Creative Cloud / Adobe installer.
- `com.aviation-photo-viewer.photo-check-tools_{version}.zip`: for manual installation.

### Option 1: Install with CCX

1. Download the `.ccx` file.
2. Double-click the `.ccx` file and follow the Adobe Creative Cloud installation prompts.
3. Restart Photoshop.
4. Open `Plugins > Photo Check` in Photoshop.

### Option 2: Manual Install

If you do not use Creative Cloud, or if the `.ccx` installer does not work, download the manual `.zip` package instead.

1. Download `com.aviation-photo-viewer.photo-check-tools_{version}.zip`.
2. Extract the zip file into the matching folder for your system.
3. Restart Photoshop.
4. Open `Plugins > Photo Check` in Photoshop.

macOS:

```text
~/Library/Application Support/Adobe/UXP/Plugins/External/
```

Windows:

```text
C:\Users\YourUserName\AppData\Roaming\Adobe\UXP\Plugins\External
```

You can also paste this into the File Explorer address bar:

```text
%APPDATA%\Adobe\UXP\Plugins\External
```

After opening the plugin, you can dock the panel to the Photoshop sidebar. Photoshop will remember the panel position.

## Development Mode

1. Open Adobe UXP Developer Tool.
2. Add this project folder as a plugin.
3. Load it into Photoshop.
4. Open a photo document and open `Plugins > Photo Check`.
