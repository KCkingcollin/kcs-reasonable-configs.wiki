If you're on something other than arch then I'm sorry to say I will not be able to help you.

## Install Script

If you use arch you can use this script instead of doing all the steps individually, HOWEVER this script will OVERWRITE you're configs and install all the optional apps as well, it'll also make a backup of any old configs in their respective folders with the ".bac" extension.

note:  
youll need to be on a arch based distro

```
source <(curl -s https://raw.githubusercontent.com/KCkingcollin/kcs-reasonable-configs/refs/heads/main/Install.sh) main
```

Follow the prompts to install the configs

That's it really, Just login normally after selecting hyprland as your environment.

There will be a first time hyprpm setup at login, but it shouldn't take long, after that it'll be fully ready to use.

note: Depending on the previous DE, you might get drooped into a black screen. DON'T PANIC, just press Ctrl+Alt+F1 or try F2-F9 if F1 doesn't show the gdm login.


## Manual Installation

### Dependencies
#### Arch repos
note:  
You'll need the extra repo enabled for some of these

```
base
linux-lts
btop
timeshift
arch-install-scripts
os-prober
efibootmgr
linux-firmware
sof-firmware
sof-tools
linux-lts-headers
grub
sudo
hyprland
hyprpaper
waybar
swaync
playerctl
polkit-gnome
gnome-keyring
pipewire
pipewire-alsa
pipewire-pulse
pipewire-jack
wireplumber
xdg-desktop-portal-hyprland
otf-geist-mono-nerd
otf-font-awesome
pavucontrol
nm-connection-editor
networkmanager
blueman
git
base-devel
flatpak
nemo
rofi-wayland
neovim
kitty
gdm
cpio
meson
cmake
zsh-autosuggestions
zsh-syntax-highlighting
zsh-history-substring-search
fastfetch
kdeconnect
npm
gtk2
gtk3
gtk4
hyprwayland-scanner
gnome-control-center
python
xdg-desktop-portal
xdg-desktop-portal-gtk
xdg-user-dirs
firefox
go
wget
pacman-contrib
parallel
cronie
grub-btrfs
```
Easy commands you can Ctrl+C (Copy) Ctrl+Shift+v into your term
```
sudo pacman -S base linux-lts btop timeshift arch-install-scripts os-prober efibootmgr linux-firmware sof-firmware sof-tools linux-lts-headers grub sudo hyprland hyprpaper waybar swaync playerctl polkit-gnome gnome-keyring pipewire pipewire-alsa pipewire-pulse pipewire-jack wireplumber xdg-desktop-portal-hyprland otf-geist-mono-nerd otf-font-awesome pavucontrol nm-connection-editor networkmanager blueman git base-devel flatpak nemo rofi-wayland neovim kitty gdm cpio meson cmake zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search fastfetch kdeconnect npm gtk2 gtk3 gtk4 hyprwayland-scanner gnome-control-center python xdg-desktop-portal xdg-desktop-portal-gtk xdg-user-dirs firefox go wget pacman-contrib parallel cronie grub-btrfs
```


#### AUR
```
hyprshot
oh-my-zsh-git
nwg-displays
pamac-all
timeshift-autosnap
rate-mirrors-bin
```

Easy commands you can Ctrl+C Ctrl+Shift+v into your term
(You'll need to install [yay](https://github.com/Jguer/yay) to use this command)
```
yay -S hyprshot oh-my-zsh-git nwg-displays pamac-all timeshift-autosnap rate-mirrors-bin 
```

#### Hyprpm 
```
hy3
hyprbars
hyprexpo
```
Easy commands you can Ctrl+C Ctrl+Shift+v into your term:
```
hyprpm update
hyprpm add https://github.com/outfoxxed/hy3
hyprpm enable hy3
hyprpm add https://github.com/hyprwm/hyprland-plugins
hyprpm enable hyprbars
hyprpm enable hyprexpo
```

#### Build Castle Shell apps
```
git clone https://github.com/KCkingcollin/castle-shell
cd castle-shell/color-checker
sudo go build -o /usr/bin/color-checker
cd ../..
```

### Installation

1. Clone this repo into Your home folder
```
git clone https://github.com/KCkingcollin/kcs-reasonable-configs
```

2. Copy files into your config directory
```
cd kcs-reasonable-configs
yes | cp -rfp config/* ~/.config/
mv ~/.config/nvim/lua/user ~/.config/nvim/lua/"$USER"
yes | cp -rfp ./.zshrc ./.themes ./.icons ./.gtkrc-2.0 ~/
yes | cp -rfp ./after.sh ~/.config/hypr/
mv ~/.config/hypr/hyprland.conf ~/.config/hypr/hyprland.conf.bac
yes | cp -rfp ./hyprland.conf.once ~/.config/hypr/hyprland.conf
```
Optionally install all the configs for the root user too
```
sudo cp -rf config/* /root/.config/
sudo mv /root/.config/nvim/lua/user /root/.config/nvim/lua/root
sudo cp -rf ./.zshrc ./.themes ./.icons ./.gtkrc-2.0 /root/
```

3. Copy the custom waybar and theme services into the user dir
```
sudo cp -rf ./theme-check.service ./waybar-hyprland.service /usr/lib/systemd/user/
```

note:  
If for some reason you installed everything in Hyprland and haven't restated Hyprland you may want to do so now just in case.

### Set up

#### 1. Hyprland
1. You should see the "hyprland" option in your display manager (login screen), select it and log in.

2. If it doesn't start right away then double check you're logged out of any other shell session, and use Ctrl+Alt+F1-F12 to open a tty and run the command ``Hyprland`` (don't forget that "H" is capitalized)

3. If the ``Hyprland`` command runs, but not when selecting it at login you may want to try a different display manager like [gdm](https://wiki.archlinux.org/title/Display_manager#Loading_the_display_manager) (you need to disable any other display manager).

#### 2. Neovim
1. Open neovim with either Super(win)+e or by typing ``nvim`` in any terminal.

2. Type ``:`` and then type ``PackerSync`` then hit enter and PackerSync will do the rest.

    note: If you're new to Neovim and want to try it with my configs then you'll have a relatively easy time, just use ``:help`` if you're ever lost, and if you want to get better at moving around in vim I also have the ThePrimeagen's "VimBeGood" plugin added just type ``:VimBeGood``, also check out [his introduction to vim on yt](https://youtube.com/playlist?list=PLm323Lc7iSW_wuxqmKx_xxNtJC_hJbQ7R&si=ytzhuJLDkFTVtJi3)

#### 3. ZSH
1. Set zsh as your default shell with this command ``chsh -s /bin/zsh $USER``

note:  
If you installed the configs for root as well then you'll need to run ``chsh -s /bin/zsh $USER``

#### 4. Flatpak
1. Just copy these commands to fix flatpak themes
```
sudo -S flatpak override --filesystem="$HOME"/.themes
sudo -S flatpak override --filesystem="$HOME"/.icons
sudo -S flatpak override --filesystem="$HOME"/.gtkrc-2.0
sudo -S flatpak override --env=GTK_THEME=Adwaita-dark
sudo -S flatpak override --env=ICON_THEME=Adwaita-dark
```
