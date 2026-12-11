# Dependencies
* zsh
* git
* [helix](https://github.com/helix-editor/helix)
* [wezterm](https://github.com/wez/wezterm) (nightly)
* [sway](https://github.com/swaywm/sway)
* [swaysome](https://gitlab.com/hyask/swaysome)
* [autotiling](https://github.com/nwg-piotr/autotiling)
* [waybar](https://github.com/Alexays/Waybar)
* [swaync](https://github.com/ErikReider/SwayNotificationCenter)
* [swayosd](https://github.com/ErikReider/SwayOSD)
* [rofi](https://github.com/davatorium/rofi)
* [wlogout](https://github.com/ArtsyMacaw/wlogout)
* [swayidle](https://github.com/swaywm/swayidle)
* [hyprlock](https://github.com/hyprwm/hyprlock)
* [grim](https://github.com/emersion/grim)
* [slurp](https://github.com/emersion/slurp)
* [swappy](https://github.com/jtheoof/swappy)
* [wl-clipboard](https://github.com/bugaevc/wl-clipboard)
* [cliphist](https://github.com/sentriz/cliphist)
* [gammastep](https://gitlab.com/chinstrap/gammastep)
* [blueman](https://github.com/blueman-project/blueman)
* [playerctl](https://github.com/altdesktop/playerctl)
* [scream](https://github.com/duncanthrax/scream)
* [rbw](https://git.tozt.net/rbw)
* [rofi-rbw](https://github.com/fdw/rofi-rbw)
* [mpv](https://github.com/mpv-player/mpv)
* [wvkbd](https://github.com/jjsullivan5196/wvkbd) (built from source, patched)
* [mpvpaper](https://github.com/GhostNaN/mpvpaper) (built from source)
* [KDE Connect](https://invent.kde.org/network/kdeconnect-kde)
* [xdg-desktop-portal-luminous](https://github.com/waycrate/xdg-desktop-portal-luminous) (built from source)
* [khal](https://github.com/pimutils/khal)
* [vdirsyncer](https://github.com/pimutils/vdirsyncer)
* [gamemode](https://github.com/FeralInteractive/gamemode)
* [adw-gtk3](https://github.com/lassekongo83/adw-gtk3)
* [Kvantum](https://github.com/tsujan/Kvantum)
* [Catppuccin](https://github.com/catppuccin) (cursors, kvantum, kde, firefox)
* [ripgrep](https://github.com/BurntSushi/ripgrep)

# Installing
For the sway desktop, follow these steps and then [[Sway]].
```
mkdir ~/.cache/zsh
alias dotfiles="git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME"

git clone --bare https://github.com/nab-os/.dotfiles $HOME/.dotfiles
dotfiles checkout
dotfiles config status.showUntrackedFiles no
git clone https://github.com/sindresorhus/pure.git ~/.config/zsh/pure
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.config/zsh/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ~/.config/zsh/zsh-syntax-highlighting

# WezTerm nightly (Ubuntu)
curl -fsSL https://apt.fury.io/wez/gpg.key | sudo gpg --yes --dearmor -o /usr/share/keyrings/wezterm-fury.gpg
echo 'deb [signed-by=/usr/share/keyrings/wezterm-fury.gpg] https://apt.fury.io/wez/ * *' | sudo tee /etc/apt/sources.list.d/wezterm.list
sudo apt update && sudo apt install wezterm-nightly

# Sway desktop (Ubuntu)
sudo apt install sway swaybg swayidle swaysome autotiling waybar sway-notification-center swayosd \
    rofi wlogout hyprlock grim slurp swappy wl-clipboard cliphist gammastep blueman lxpolkit \
    playerctl wtype gir1.2-gtklayershell-0.1 kdeconnect khal vdirsyncer libsecret-tools gamemode \
    qt5-style-kvantum qt6-style-kvantum libmpv-dev
# Then build mpvpaper and xdg-desktop-portal-luminous, and fetch adw-gtk3 and the Catppuccin themes

#Be carefull when directly executing a script after downloading it !!!
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```
