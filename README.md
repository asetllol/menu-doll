# Menu Doll

A lightweight client-side Fabric mod that displays your player model with your current skin in the Minecraft main menu and pause menu.

The model follows the direction of your cursor, giving the menu a more personal and dynamic look.

## ✨ Features

* 🧍 Displays your player model using your current Minecraft skin
* 🖱️ The model looks towards your cursor
* 🏠 Supports the main menu
* ⏸️ Supports the in-game pause menu
* ⚙️ Configurable appearance and position (separately for main menu and pause menu)
* 👤 Optional username display
* 🎨 Adjustable model size
* ↔️ Adjustable X and Y offset
* 🌓 Adjustable username background opacity
* 🌍 Multiple language translations
* 🪶 Lightweight and purely visual — does not affect gameplay

## 📸 Screenshots

| Main Menu | Pause Menu |
| :---: | :---: |
| ![Main Menu Preview](https://cdn.modrinth.com/data/FUEiFm9V/images/03b685cc5905ff137bf3b95cf30559b1eb4bad1a.png) | ![Pause Menu](https://cdn.modrinth.com/data/FUEiFm9V/images/a44bb0de8e2d5c1ead83ea26be752c7208079132.png) |

## ⚙️ Configuration

> **Note:** To access the in-game settings screen, you need to have [**Mod Menu**](https://modrinth.com/mod/modmenu) installed (along with **Fabric API**, which Mod Menu requires). Without Mod Menu, the mod still works and can be configured via `config/menu_doll.json`.

![Mod Settings Screen](https://cdn.modrinth.com/data/FUEiFm9V/images/ded0b628fed79e9c5a68cb9386f7b00d21bd1294.png)

Menu Doll lets you customize the model separately for the **main menu** and **pause menu**:

| Option                  | Description                                              |
| ----------------------- | -------------------------------------------------------- |
| **Show Doll**           | Enable or disable the player model                       |
| **Side**                | Place the model to the left or right of the menu buttons |
| **Show Name**           | Display your Minecraft username above the model          |
| **Size**                | Change the model size                                    |
| **X Offset**            | Move the model horizontally                              |
| **Y Offset**            | Move the model vertically                                |
| **Name Background**     | Adjust the opacity of the background behind the username |
| **Reset All**           | Restore the default configuration                        |

## 🌍 Translations

Menu Doll currently includes translations for:

* 🇺🇸 English
* 🇷🇺 Russian
* 🇰🇿 Kazakh
* 🇺🇦 Ukrainian
* 🇧🇾 Belarusian
* 🇩🇪 German
* 🇫🇷 French
* 🇪🇸 Spanish
* 🇧🇷 Brazilian Portuguese
* 🇯🇵 Japanese

More translations may be added in future updates.

## 📦 Installation

### Requirements

* **Minecraft** (matching mod version)
* **Fabric Loader**
* **Java 25**

### Optional (for in-game settings)

* [**Mod Menu**](https://modrinth.com/mod/modmenu) — required only to open the configuration screen in-game
* [**Fabric API**](https://modrinth.com/mod/fabric-api) — required by Mod Menu

Download the latest `.jar` file from **Modrinth** or the **Releases** section of the GitHub repository, place it into your Minecraft `mods` folder, and launch the game with your Fabric profile.

## 🛠️ Building from Source

Clone the repository:

```bash
git clone https://github.com/asetllol/menu-doll.git
cd menu-doll
```

Build the mod with Gradle:

### Windows

```powershell
.\gradlew.bat build
```

### Linux / macOS

```bash
./gradlew build
```

The compiled `.jar` files will be available in:

```text
build/libs/
```

## 💻 Development

Menu Doll is developed using:

* **Java 25**
* **Fabric**
* **Gradle**

The source code is available under the `src/main` directory.

## 📜 License

Licensed under the **MIT License**.

## ❤️ Credits

Created by **Asset Zhaskairat / @user_aset / froe1**.

If you enjoy the mod, consider leaving a ⭐ on the GitHub repository!
