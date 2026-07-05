# ❄️ Dotfiles

Welcome to my personal dotfiles repository! This configuration features a modern, keyboard-driven Wayland environment utilizing the **Niri** scroll window manager, the **Noctalia** desktop shell, and the **Kitty** terminal emulator.

---

## 🎨 Theme Overview

- **Window Manager (Niri):** Styled with a soft Catppuccin-inspired look (featuring active border color `#f5c2e7` / Pink and inactive border color `#9399b2` / Lavender).
- **Desktop Shell (Noctalia):** Dracula color palette (`#bd93f9` / `#ff79c6` / `#8be9fd`).
- **Terminal (Kitty):** Tokyo Night theme (`#1a1b26` background, `#a9b1d6` foreground).

---

## 📂 Repository Structure

The configuration files are organized as follows:

```
.
├── kitty/
│   └── kitty.conf        # Kitty terminal configuration (Tokyo Night theme, JetBrainsMono Nerd Font)
├── niri/
│   └── config.kdl        # Niri scroll window manager configuration & keybindings
└── noctalia/
    ├── colors.json       # Color palette definitions (Dracula-based)
    ├── settings.json     # Noctalia shell configuration (widgets, app launcher, audio, etc.)
    └── plugins.json      # Configured plugins for Noctalia
```

---

## ⌨️ Essential Keyboard Shortcuts

Here are the primary keybindings configured in [niri/config.kdl](file:///home/lyammm/Documents/projects/personal/Dotfiles/niri/config.kdl):

| Keybinding | Action |
|---|---|
| `Mod + Return` | Launch Terminal ([Kitty](file:///home/lyammm/Documents/projects/personal/Dotfiles/kitty/kitty.conf)) |
| `Mod + B` | Launch Web Browser (Librewolf) |
| `Mod + Shift + F` | Launch File Manager (Nemo) |
| `Mod + D` | Toggle App Launcher ([Noctalia Shell](file:///home/lyammm/Documents/projects/personal/Dotfiles/noctalia/settings.json)) |
| `Super + Alt + L` | Lock Screen (`pikabar-lock`) |
| `Mod + Shift + Q` | Log Out (`wlogout`) |
| `Mod + Q` | Close Active Window |
| `Mod + H` / `J` / `K` / `L` | Focus Column/Window (Left / Down / Up / Right) |
| `Mod + Ctrl + H` / `J` / `K` / `L` | Move Column/Window (Left / Down / Up / Right) |
| `Mod + 1` - `9` | Switch Workspaces 1-9 |
| `Mod + Ctrl + 1` - `9` | Move Column to Workspace 1-9 |
| `Mod + F` | Toggle Fullscreen |
| `Mod + R` | Switch Preset Column Widths |
| `Mod + C` | Center Focused Column |
| `Mod + V` | Toggle Window Floating |
| `Mod + P` | Take Screenshot |

---

## 🛠️ Main Dependencies

To use these dotfiles fully, you'll need the following packages installed:

- **Window Manager:** `niri`
- **Shell / Panels:** `noctalia` (and `quickshell`)
- **Terminal Emulator:** `kitty`
- **Fonts:** `JetBrainsMono Nerd Font`
- **Applications:** `librewolf`, `nemo`, `wlogout`
- **Helper Tools:** `pikabar-lock` (for locking), `pamixer` (for volume control), `mate-polkit` (for polkit authentication), `hypridle` (for idle management).

---

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ilhamyusuf27/dotfiles.git ~/.config/dotfiles
   ```

2. **Symlink the configuration directories to your `~/.config` folder:**
   ```bash
   ln -s ~/.config/dotfiles/kitty ~/.config/kitty
   ln -s ~/.config/dotfiles/niri ~/.config/niri
   ln -s ~/.config/dotfiles/noctalia ~/.config/noctalia
   ```

3. **Log in to a Niri session** and enjoy your custom workspace!
