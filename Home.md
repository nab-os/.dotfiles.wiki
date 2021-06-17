`git clone --bare https://github.com/nab-os/.dotfiles $HOME/.dotfiles`
`alias dotfiles="git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME"`
`dotfiles checkout`
`git clone https://github.com/zsh-users/zsh-autosuggestions ~/.config/zsh/zsh-autosuggestions`
`git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ~/.config/zsh/zsh-syntax-highlighting`

`#Be carefull when directly executing a script after downloading it !!! Especially since Starship need sudo rights to install`
`sh -c "$(curl -fsSL https://starship.rs/install.sh)"`