# Dependencies
* zsh
* git
* [helix](https://github.com/helix-editor/helix)
* [wezterm](https://github.com/wez/wezterm)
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
* [ripgrep](https://github.com/BurntSushi/ripgrep)

# Installing
```
mkdir ~/.cache/zsh
alias dotfiles="git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME"

git clone --bare https://github.com/nab-os/.dotfiles $HOME/.dotfiles
dotfiles checkout
dotfiles config status.showUntrackedFiles no
git clone https://github.com/sindresorhus/pure.git ~/.config/zsh/pure
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.config/zsh/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ~/.config/zsh/zsh-syntax-highlighting

# Sway desktop (Ubuntu)
sudo apt install sway swaybg swayidle swaysome autotiling waybar sway-notification-center swayosd \
    rofi wlogout hyprlock grim slurp swappy wl-clipboard cliphist gammastep blueman lxpolkit \
    playerctl wtype gir1.2-gtklayershell-0.1

#Be carefull when directly executing a script after downloading it !!!
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```
