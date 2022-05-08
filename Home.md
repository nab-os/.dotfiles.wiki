# Dependencies
* zsh
* git
* neovim (and it's config dependencies):
  * [black](https://github.com/psf/black)
  * [fzf](https://github.com/junegunn/fzf)
  * [ag](https://github.com/ggreer/the_silver_searcher) 
  * [ripgrep](https://github.com/BurntSushi/ripgrep)
* [alacritty](https://github.com/alacritty/alacritty)
* [sway](https://github.com/swaywm/sway)
* [waybar](https://github.com/Alexays/Waybar)
* [swayidle](https://github.com/swaywm/swayidle)
* [swaylock-effects](https://github.com/mortie/swaylock-effects)
* [mako](https://github.com/emersion/mako)
* [grim](https://github.com/emersion/grim)
* [slurp](https://github.com/emersion/slurp)
* [wl-clipboard](https://github.com/bugaevc/wl-clipboard)
* [gammastep](https://gitlab.com/chinstrap/gammastep)
* [scream](https://github.com/duncanthrax/scream)
* [rbw](https://git.tozt.net/rbw)
* [rofi-rbw](https://github.com/fdw/rofi-rbw)
* [sway-launcher-desktop](https://github.com/Biont/sway-launcher-desktop)
* [realmenu](https://github.com/nab-os/realmenu)
* [starship](https://github.com/starship/starship)

# Installing
```
mkdir ~/.cache/zsh
alias dotfiles="git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME"

git clone --bare https://github.com/nab-os/.dotfiles $HOME/.dotfiles
dotfiles checkout
dotfiles config status.showUntrackedFiles no
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.config/zsh/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ~/.config/zsh/zsh-syntax-highlighting

git clone https://github.com/nab-os/realmenu ~/.config/realmenu
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.config/realmenu/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ~/.config/realmenu/zsh-syntax-highlighting
ln -s ~/.config/realmenu/swayconfig ~/.config/sway/configs-enabled/53-realmenu.conf

#Be carefull when directly executing a script after downloading it !!!
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
cargo install starship
```