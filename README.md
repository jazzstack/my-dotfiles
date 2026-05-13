## Installation

> These dotfiles are configured for my personal setup. Use only what you need.

### Automatic Install

```bash
git clone https://github.com/deridray/dotfiles.git
cd dotfiles
chmod +x install.sh
./install.sh
```

---

## Manual Installation

### Core Packages

```bash
paru -Syu --needed \
stow librewolf-bin kitty thunar yazi neovim \
hyprland hyprlock hypridle hyprpicker rofi waybar \
sddm swaync fastfetch btop mission-center \
mpv qimgv pavucontrol fish starship \
nwg-look nwg-displays nwg-clipman \
flatpak xarchiver ncdu
```

### System / Drivers

```bash
paru -Syu --needed \
base-devel git cmake ninja wget \
pipewire wireplumber pipewire-pulse pipewire-alsa \
networkmanager bluez blueman \
xdg-desktop-portal xdg-desktop-portal-hyprland \
btrfs-progs ntfs-3g gvfs gvfs-dnssd \
wl-clipboard cliphist ffmpeg unzip 7zip \
fzf zoxide playerctl openssh
```

### Fonts & Themes

```bash
paru -Syu --needed \
tokyonight-gtk-theme-git adw-gtk-theme \
papirus-icon-theme bibata-cursor-theme-bin \
noto-fonts noto-fonts-emoji nerd-fonts \
ttf-font-awesome inter-font ttf-roboto
```

---

## Optional Packages

```bash
paru -Syu --needed \
discord spotify thunderbird \
steam heroic-games-launcher-bin \
prismlauncher obs-studio \
gpu-screen-recorder gpu-screen-recorder-ui \
visual-studio-code-bin bitwarden \
jdk8-openjdk jdk17-openjdk jdk21-openjdk
```

---

## Extras

### Vencord

```bash
sh -c "$(curl -sS https://raw.githubusercontent.com/Vendicated/VencordInstaller/main/install.sh)"
```

### Spicetify

```bash
curl -fsSL https://raw.githubusercontent.com/spicetify/cli/main/install.sh | sh
```

---

## Shell Setup

### Fish

```bash
chsh -s /usr/bin/fish
sudo chsh -s /usr/bin/fish root
```

### Zsh

```bash
chsh -s $(which zsh)
sudo chsh -s /usr/bin/zsh root
```

Install plugins:

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

---

## Services

Enable GPU Screen Recorder UI:

```bash
systemctl enable --now --user gpu-screen-recorder-ui
```

---

## WebHID Support

```bash
echo 'KERNEL=="hidraw*", MODE="0666"' | sudo tee /etc/udev/rules.d/99-webhid.rules

sudo udevadm control --reload-rules && sudo udevadm trigger
```
