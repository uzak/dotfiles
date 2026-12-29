# Install

## Basic setup

    sudo sh -c "echo \"$USER ALL=NOPASSWD: ALL\" >> /etc/sudoers"
    sudo paperconfig -p a4
    
    gsettings set org.gnome.Ptyxis visual-bell false        # no visual bell in terminal
    gsettings set org.gnome.desktop.wm.preferences resize-with-right-button true
    gsettings set org.gnome.desktop.wm.preferences audible-bell false
    gsettings set org.gnome.desktop.wm.preferences visual-bell false
    
    # turn off power button led
    echo 0 | sudo tee /sys/devices/platform/thinkpad_acpi/leds/tpacpi::power/brightness
    
    # no ubuntu pro ads
    sudo pro config set apt_news=false
    
    $ cat /etc/environment

    PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games"

    LC_ALL=en_US.UTF-8
    EDITOR=vi

## Basic tools
 
    sudo apt update
    sudo apt dist-upgrade
    sudo apt install -y zsh autojump        # zsh + tools for plugins
    sudo apt install -y vim neovim vim-gui-common
    sudo apt install -y git tig universal-ctags cloc bat ack fzf ripgrep cscope
    sudo apt install -y autoconf make cmake build-essential 
    sudo apt install -y tmux mc tree curl net-tools jq fd-find iproute2
    sudo apt install -y iotop iftop htop bmon
    sudo apt install -y gimp geeqie 
    sudo apt install -y mpv
    sudo apt install -y gnome-tweaks
    sudo apt install -y python3 python3-pip pipenv python3-sphinx ipython3
    sudo apt install -y pass gnupg upass 
    sudo apt install -y newsboat
    sudo apt install -y aria2 
    sudo apt install -y colordiff
    sudo apt install -y plantuml # drawio asciio
    sudo apt install -y libreoffice libreoffice-gnome libreoffice-gtk3
    sudo apt install -y mythes-sk libreoffice-l10n-sk hyphen-sk
    sudo apt install -y texlive-fonts-recommended texlive-latex-recommended 
    sudo apt install -y pandoc texlive-latex-base texlive-xetex texlive-lang-czechslovak
    sudo apt install -y eza
    sudo apt install -y traceroute host
    sudo apt install -y pwgen
    sudo apt install -y hugo
    sudo apt install -y mpd mpc
    sudo apt install -y yarnpkg  # for etymolog-ui
    sudo apt install docker.io docker-compose
    sudo usermod -a -G docker $USER
    sudo apt autoremove

## Snap

    sudo snap install --classic codium
    sudo snap install --classic pycharm-professional
    sudo snap install asciiquarium
    sudo snap install localsend
    sudo snap remove firefox

## Extras

* add fingerprint to the user
* google-chrome
* dropbox
* zsh: sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
* dotfiles ~/repos/dotfiles/install.sh
* vocalinux
* import gpg key from backup
* uv: 
    curl -LsSf https://astral.sh/uv/install.sh | sh
    ~/.local/bin/uv venv ~/.venvs/default
    uv pip install pathvalidate yt-dlp ply


### VimPC

```
cd ~/repos
git clone https://github.com/boysetsfrog/vimpc
sudo apt install libncurses-dev libmpdclient-dev libcurl4-gnutls-dev libtag-dev
cd vimpc
./autogen.sh
./configure
make -j 8
sudo make install clean
sudo apt install mpd mpc
sudo systemctl start mpd
```
