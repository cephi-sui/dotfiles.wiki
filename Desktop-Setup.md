# Desktop Environment Pre-Setup
## Audio
PipeWire is a multimedia framework which supports all sound servers.
```shell
sudo pacman -Syu pipewire pipewire-audio pipewire-jack pipewire-pulse pipewire-alsa
```
Some speakers may require ALSA firmware extras, like `sof-firmware`.

## Bluetooth
```shell
sudo pacman -Syu bluez bluez-utils && sudo systemctl enable --now bluetooth.service
```

Install `blueman` for a GUI.
```shell
sudo pacman -Syu blueman
```

## Basic and Graphical Fonts
```shell
sudo pacman -Syu gnu-free-fonts noto-fonts noto-fonts-cjk noto-fonts-emoji noto-fonts-extra nerd-fonts
```

```shell
sudo mkdir -p /etc/fonts/conf.d/
sudo ln -s /usr/share/fontconfig/conf.avail/10-nerd-font-symbols.conf !$
```

---

# Hyprland
## Feature Overview
|     |     |
| --- | --- |
| Compositor | [Hyprland](https://wiki.archlinux.org/title/Hyprland) |
| Display Manager | [SDDM](https://wiki.archlinux.org/title/SDDM) |
| Policy Kit | [KDE](https://wiki.archlinux.org/title/Polkit) |
| Status Bar | [Waybar](https://archlinux.org/packages/extra/x86_64/waybar/) |
| Application Launcher & Menu | [Fuzzel](https://archlinux.org/packages/extra/x86_64/fuzzel/) |
| Notifications | [SwayNotificationCenter](https://aur.archlinux.org/packages/swaync) |
| ~Onscreen Display~ | ~[SwayOSD](https://aur.archlinux.org/packages/swayosd-git)~ |
| Screenshot | [Grimblast](https://github.com/hyprwm/contrib/tree/main/grimblast) (using `grim`, `slurp`, `hyprpicker`) |
| Wallpaper | [swww](https://aur.archlinux.org/packages/swww) (+ [waypaper](https://aur.archlinux.org/packages/waypaper)) |
| Lockscreen | [Hyprlock](https://archlinux.org/packages/extra/x86_64/hyprlock/) |

## Basic Applications
Browser
```shell
sudo pacman -Syu firefox
```

- Terminal out-of-the-box:
  ```shell
  sudo pacman -Syu kitty
  ```
- Terminal that requires editing `~/.config/hypr/hyprland.conf`:
  ```shell
  sudo pacman -Syu alacritty
  ```

Dolphin (File Browser) + Ark (Archive Browser)
```shell
sudo pacman -Syu dolphin dolphin-plugins kdegraphics-thumbnailers libheif qt5-imageformats kdesdk-thumbnailers ffmpegthumbs taglib kompare ark
```

Pavucontrol (Audio Device Control)
```shell
sudo pacman -Syu pavucontrol
```

System Monitoring
```shell
sudo pacman -Syu htop nvtop btop neofetch speedtest-cli
```

## Window Manager and Display Manager
```shell
sudo pacman -Syu hyprland sddm wl-clipboard wtype && sudo systemctl enable sddm
```

### Scaling
To get X11 applications to scale properly, go to the scaling section of this repo's `~/.config/hypr/hyprland.conf`
- QT: Env variable `QT_SCALE_FACTOR` (float)
- GTK: Env variable `GDK_SCALE` (integer)

For Electron applications either:
- Add `--force-device-scale-factor=<float>` to the `.desktop` in  `/usr/share/applications/`
- Just use `ctrl++` in the application itself.

### Necessary Packages
```shell
sudo pacman -Syu xdg-desktop-portal-hyprland xdg-desktop-portal-kde xdg-desktop-portal-gtk xwaylandvideobridge qt5-wayland qt6-wayland jq
```

Install media and brightness controls.
```shell
sudo pacman -Syu playerctl brightnessctl
```

If desired, install `wev` ( `ctrl` + `c`  to exit ) to determine keycodes for `~/.config/hypr/hyprland.conf`

## Screenshotting
For screenshots, the `grimblast` script will freeze the screen using
 `hyprpicker`, select a region using `slurp`, and screenshot using `grim`.

```shell
sudo pacman -Syu grim slurp
```
```shell
paru -S hyprpicker
```

Pull this repo [https://github.com/hyprwm/contrib/](https://github.com/hyprwm/contrib/tree/main) and run `make install`.
```shell
cd ~/Downloads/git && git clone https://github.com/hyprwm/contrib.git && cd contrib/grimblast && sudo make install
``` 

## Policy Kit
```shell
sudo pacman -Syu polkit-kde-agent
```

> `~/.config/hypr/hyprland.conf` 
```ini
exec-once=/usr/lib/polkit-kde-authentication-agent-1
```

## Screen Rotation (For Tablet PCs)
Install `iio-hyprland`, which will pull `iio-sensor-proxy` as a dependency.
```shell
paru -S iio-hyprland
```

Run `hyprctl monitors` to obtain desired monitor for rotation.

> It may be necessary to specify the monitor in `~/.config/hypr/hyprland.conf` like so.
```ini
monitor = $mainMoni,preferred,auto,auto
```

Run the programs at startup.
> `~/.config/hypr/hyprland.conf`
```ini
exec-once = iio-sensor-proxy & iio-hyprland
```

## Lockscreen
```shell
sudo pacman -Syu hyprlock
```

Swaylock can be run with the following command:
```shell
swaylock --daemonize --indicator-caps-lock --show-failed-attempts
```

This command will get called with the `fuzzel-power-menu` script (see below).

## Application Launcher & Menu
Fuzzel is a smaller, faster application launcher than Rofi, while still providing the base dmenu functionality necessary.

```shell
sudo pacman -Syu fuzzel
```

> `~/.config/hypr/hyprland.conf`
```ini
bindr = $mainMod, Super_L, exec, killall fuzzel || fuzzel
```

### Clipboard History
See below.

### Emoji Selector
Bemoji has history built-in and sends the emoji list via dmenu. Requires `wtype` to type the emoji.  
It also allows for easily adding new entries like kaomoji :D

```shell
paru -S bemoji
```

Bemoji is run with Fuzzel as its picker.
```shell
BEMOJI_PICKER_CMD="fuzzel -d" bemoji -tc
```

> `~/.config/hypr/hyprland.conf` 
```ini
bind = $mainMod, 60, exec, killall fuzzel; BEMOJI_PICKER_CMD="fuzzel -d" bemoji -t # Super + .
```

### Wi-Fi Menu
A basic, custom-made nmcli frontend script stored in `~/.config/fuzzel/` using Material Design icons to match the riced Waybar.

### Power Menu
A script stored in `~/.config/fuzzel/` which makes use of `swaylock` (see above).

One fun way to call this menu is via the power button.  
To do so, modify `/etc/systemd/logind.conf` to ignore the power key.  
Then bind the power key in Hyprland.
> `~/.config/hypr/hyprland.conf`
```ini
bind = , XF86PowerOff, exec, ~/.config/fuzzel/fuzzel-power-menu
```

## Status Bar
Waybar is a simple GTK-based status bar.
```shell
sudo pacman -Syu waybar
```

### Notes on editing config
- Uncomment the layer top line so that waybar appears on top of windows
- Remove/add desired modules
- Replace "sway" with "hyprland"
- Change "focused" to "active" when referring to workspaces
- <https://www.reddit.com/r/hyprland/comments/12gn52e/comment/jfofgv4/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button> Monitor-independent workspaces idea which is turned into a script for these dotfiles.

## Clipboard
Cliphist is a program that stores clipboard history that can be read out later.
```shell
sudo pacman -Syu cliphist
```

> `~/.config/hypr/hyprland.conf`
```ini
exec-once = wl-paste --type text --watch cliphist store #Stores only text data
exec-once = wl-paste --type image --watch cliphist store #Stores only image data
bind = $mainMod, V, exec, killall fuzzel; cliphist list | fuzzel -d | cliphist decode | wl-copy
```

## Notifications
SwayNotificationCenter is a nice GTK-based notification center which supports
 widgets for various purposes, like music.
```shell
paru -S swaync
```

> `~/.config/hypr/hyprland.conf`
```ini
exec-once = swaync
bind = $mainMod, N, exec, swaync-client -t -sw
```

## Wallpaper
- Static:
  ```shell
  sudo pacman -Syu hyprpaper
  ```
- Animated:
  ```shell
  paru -S swww waypaper-git
  ```

## Default Applications
```shell
sudo pacman -Syu perl-file-mimeinfo
```

Set default application for given filetype:
```shell
mimeopen -d <filename>.<filetype>
```

## Aesthetics
### Font
FiraMono Nerd Font.  
FiraMono Nerd Font Mono and FiraMono Nerd Font Propo are used as needed.  
FiraCode is not used to avoid having to deal with ligatures.

### Color Scheme
Catppuccin Macchiato Lavender.  
Provides a nice balance as a dark mode that isn't too dark.  
Lavender is simply a nice pastel purple accent.

### Hyprland
<https://github.com/catppuccin/hyprland>

### Alacritty
<https://github.com/catppuccin/alacritty>

### SDDM
<https://github.com/Kangie/sddm-sugar-candy>

```shell
sudo pacman -S --needed sddm qt5-graphicaleffects qt5-quickcontrols2 qt5-svg
git clone https://github.com/Kangie/sddm-sugar-candy && cd sddm-sugar-candy
sudo mkdir /usr/share/sddm/themes/sugar-candy
sudo cp -r . !$
sudo cp /usr/lib/sddm/sddm.conf.d/default.conf /etc/sddm.conf
```

> `/etc/sddm.conf` 
  ```ini
  [Theme]
  Current=sugar-candy
  ```

### Swaylock
<https://github.com/catppuccin/swaylock>

### Fuzzel
<https://github.com/catppuccin/fuzzel>

### Waybar
<https://github.com/catppuccin/waybar>

### SwayNotificationCenter
<https://github.com/catppuccin/swaync>

### Qt & GTK
<https://wiki.archlinux.org/title/Uniform_look_for_Qt_and_GTK_applications>

#### Qt
```shell
sudo pacman -Syu qt6ct kvantum
```

<https://github.com/catppuccin/Kvantum>
> `~/.config/hypr/hyprland.conf`
  ```
  env = QT_QPA_PLATFORMTHEME,qt5ct
  ```

Using qt5ct, set the style to Kvantum.  
Using Kvantum, set the theme to Catppuccin and enable transparency as necessary.  
**NOTE**: Kvantum uses "reduction in opacity" rather than just "opacity", so if the desired opacity is 70%, use 30%.

#### GTK
```shell
sudo pacman -Syu nwg-look gnome-themes-extra
```
```shell
paru -S catppuccin-gtk-theme-mocha catppuccin-gtk-theme-macchiato catppuccin-gtk-theme-frappe catppuccin-gtk-theme-latte
```

Use nwg-look to set the theme. If that fails, the theme can be manually set.
> `~/.config/hypr/hyprland.conf`
  ```
  env = GTK_THEME,Catppuccin-Macchiato-Standard-Lavender-Dark:dark
  env = GTK2_RC_FILES,/usr/share/themes/Catppuccin-Macchiato-Standard-Lavender-Dark/gtk-2.0/gtkrc
  ```

### Icons
```shell
sudo pacman -S papirus-icon-theme
```
```shell
paru -S papirus-folders-catppuccin-git && papirus-folders -h
```

### Wallpaper
<https://www.artstation.com/artwork/4Xa124>

### Firefox
Improving the Firefox experience.  
<https://github.com/yokoffing/Betterfox>

Improving the Firefox look and feel.  
<https://github.com/migueravila/SimpleFox>

Getting ride of that stupid copilot ad in github.  
<https://github.com/guest271314/no-copilot-ad>

Can make things simple by placing this in `.../default-release/chrome/userContent.css` 
```css
@-moz-document domain(github.com) {
    .react-code-size-details-in-header:nth-of-type(2),[data-testid="copilot-popover-button"]{display:none!important}
}
```

<https://github.com/catppuccin/firefox>