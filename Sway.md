# Sway
After the [[Home]] steps:
```
sudo install -m 755 ~/.local/bin/sway-gnome-session /usr/local/bin/
sudo install -m 644 ~/.local/share/sway-kit/sway-gnome.desktop /usr/share/wayland-sessions/
sudo sed -i 's/^#Experimental = false$/Experimental = true/' /etc/bluetooth/main.conf
sudo locale-gen en_GB.UTF-8

sway-kit-gnome-to-sway
systemctl --user daemon-reload

gsettings set org.gnome.desktop.interface gtk-theme 'adw-gtk3-dark'
gsettings set org.gnome.desktop.interface icon-theme 'Papirus-Dark'
gsettings set org.gnome.desktop.interface cursor-theme 'catppuccin-mocha-mauve-cursors'
gsettings set org.gnome.desktop.interface accent-color 'purple'
flatpak install --user flathub org.gtk.Gtk3theme.adw-gtk3-dark org.kde.KStyle.Kvantum//6.10
flatpak override --user --filesystem=xdg-config/gtk-3.0:ro --filesystem=xdg-config/gtk-4.0:ro \
    --filesystem=xdg-config/Kvantum:ro --filesystem=xdg-config/kdeglobals:ro --env=QT_STYLE_OVERRIDE=kvantum
```

# Builds
```
git clone https://github.com/GhostNaN/mpvpaper && cd mpvpaper
meson setup build --prefix ~/.local && ninja -C build install

git clone https://github.com/waycrate/xdg-desktop-portal-luminous && cd xdg-desktop-portal-luminous
meson setup build --prefix /usr/local && ninja -C build && sudo ninja -C build install
sudo cp misc/luminous.portal /usr/share/xdg-desktop-portal/portals/

git clone -b v0.15 https://github.com/jjsullivan5196/wvkbd && cd wvkbd
git apply ~/.local/share/sway-kit/wvkbd-first-seat.patch && make && install -m 755 wvkbd-mobintl ~/.local/bin/
```
Themes: [adw-gtk3](https://github.com/lassekongo83/adw-gtk3/releases), [Catppuccin cursors](https://github.com/catppuccin/cursors/releases).

Then log out and pick "Sway (GNOME apps)".
