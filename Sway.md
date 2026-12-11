# Sway (GNOME apps)
Sway with the dotfiles' config on top of an Ubuntu GNOME install: GNOME's apps, settings and services keep working, and GNOME stays available at login. After the [[Home]] steps (dotfiles checked out, packages installed):

# Root steps
```
# Login-screen entry "Sway (GNOME apps)"
sudo install -m 755 ~/.local/bin/sway-gnome-session /usr/local/bin/sway-gnome-session
sudo install -m 644 ~/.local/share/sway-kit/sway-gnome.desktop /usr/share/wayland-sessions/

# Virtual pen/touch for the iPad seat (Weylus), DPI and light of the Corsair Harpoon (harpoon-onboard)
echo 'KERNEL=="uinput", SUBSYSTEM=="misc", TAG+="uaccess", OPTIONS+="static_node=uinput"' \
    | sudo tee /etc/udev/rules.d/71-sway-kit-uinput.rules
echo 'KERNEL=="hidraw*", ATTRS{idVendor}=="1b1c", ATTRS{idProduct}=="1b3c|1b75", TAG+="uaccess"' \
    | sudo tee /etc/udev/rules.d/71-sway-kit-corsair-mouse.rules
sudo udevadm control --reload && sudo udevadm trigger

# Headset batteries in the bar
sudo sed -i 's/^#Experimental = false$/Experimental = true/' /etc/bluetooth/main.conf
```

# This machine
```
sway-kit-gnome-to-sway          # keyboard, touchpad, screens, cursor, wallpaper from GNOME's settings
systemctl --user daemon-reload

# Look: Catppuccin Mocha everywhere (GNOME shares these settings)
gsettings set org.gnome.desktop.interface gtk-theme 'adw-gtk3-dark'
gsettings set org.gnome.desktop.interface icon-theme 'Papirus-Dark'
gsettings set org.gnome.desktop.interface cursor-theme 'catppuccin-mocha-mauve-cursors'
gsettings set org.gnome.desktop.interface accent-color 'purple'
gsettings set org.blueman.general plugin-list "['!StatusNotifierItem']"
flatpak install --user flathub org.gtk.Gtk3theme.adw-gtk3-dark org.kde.KStyle.Kvantum//6.10
flatpak override --user --filesystem=xdg-config/gtk-3.0:ro --filesystem=xdg-config/gtk-4.0:ro \
    --filesystem=xdg-config/Kvantum:ro --filesystem=xdg-config/kdeglobals:ro --env=QT_STYLE_OVERRIDE=kvantum

# Animated wallpaper (optional): one line, a video path
mkdir -p ~/.config/sway-kit && echo ~/Videos/wallpaper.mp4 > ~/.config/sway-kit/wallpaper
```

# Downloads and builds
```
# GTK theme and cursors (into ~/.local/share/themes and ~/.local/share/icons)
#   https://github.com/lassekongo83/adw-gtk3/releases       adw-gtk3 and adw-gtk3-dark
#   https://github.com/catppuccin/cursors/releases          catppuccin-mocha-mauve-cursors.zip

# mpvpaper (animated wallpaper)
git clone https://github.com/GhostNaN/mpvpaper && cd mpvpaper
meson setup build --prefix ~/.local && ninja -C build install

# xdg-desktop-portal-luminous (KDE Connect remote control in sway), needs Rust >= 1.99
git clone https://github.com/waycrate/xdg-desktop-portal-luminous && cd xdg-desktop-portal-luminous
meson setup build --prefix /usr/local && ninja -C build && sudo ninja -C build install
sudo cp misc/luminous.portal /usr/share/xdg-desktop-portal/portals/
```

# Accounts
* Lights: click the bulb in the bar and paste a Home Assistant long-lived access token (kept in the keyring). Server: `~/.config/sway-kit/home-assistant-url`.
* Calendar: a Nextcloud app password in the keyring, then a `~/.config/vdirsyncer/config` pointing at your server:
```
secret-tool store --label="Nextcloud CalDAV (vdirsyncer)" service nextcloud-caldav
vdirsyncer discover && vdirsyncer sync
systemctl --user enable --now vdirsyncer.timer
```
* Phone: pair from the KDE Connect app; set the device's `incoming_path` to `~/Downloads/KDE Connect` (a plain path) in `~/.config/kdeconnect/<device>/kdeconnect_share/config`.

Then log out and pick "Sway (GNOME apps)" with the gear icon on the login screen.
