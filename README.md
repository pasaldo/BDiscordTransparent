# Liquid Glass — Discord Theme

A custom translucent, glassmorphism-inspired theme for **Discord** featuring frosted popouts, subtle specular borders, customizable background blur, and clean monochrome/translucent controls.

## Requirements

* **Discord** (Desktop Client)
* **[BetterDiscord](https://betterdiscord.app/)** — Required to inject and apply custom `.theme.css` files in Discord.

---

## Views & Preview

### Main Interface
![Main View](./images/general_view.png)

### UI Components & Translucent Controls
| Server Sidebar & Voice Badge | Call Controls & Tooltips |
| :---: | :---: |
| ![Sidebar view](./images/ServerSidebar_view.png) | ![controls view](./images/CallControlls_view.png) |



---

## Installation

1. Download and install **BetterDiscord** for your Discord client.
2. Download the `.theme.css` file from this repository.
3. Open **Discord** and go to **User Settings** (`⚙️`) > **BetterDiscord** > **Themes**.
4. Click **Open Themes Folder** (or navigate manually to your OS themes directory):
   * **Windows:** `%appdata%\BetterDiscord\themes`
   * **Linux:** `~/.config/BetterDiscord/themes`
   * **macOS:** `~/Library/Application Support/BetterDiscord/themes`
5. Move the downloaded `.theme.css` file into the folder.
6. Return to Discord's **Themes** tab and toggle the theme **ON**.

---

## Customization

You can tweak the background image, blur intensity, transparency, and corner roundness by editing the variables inside the `:root` block at the top of the CSS file:

```css
:root {
  --app-bg: url(YOUR_IMAGE_URL_HERE); /*in the case you dont want it to be translucent*/
  --app-blur: 6px;
  --app-margin: 24px;
  --app-radius: 18px;
  --main-content-opacity: 0.27;
  --sidebar-opacity: 0.34;
}
```