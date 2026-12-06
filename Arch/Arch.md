# Arch linux config notes

# post install setup

## Random Notes

I like to make a down loads folder here.

### Making directories
mkdir Downloads

### Network shares
We have a NAS that i like to use for backup and transfering files between devices.

sudo pacman -S cifs-utils

I had to reboot because idk what is really needed for cifs to be loaded on.

sudo mkdir /mnt/File

sudo mkdit /etc/samba/credentials
sudo touch /etc/samba/credentials/files

Inside the new file we will add the below replace the username and password with the correct values.

username=<network username>
password=<network username password>

Once this is done lets lock the file

sudo chmod 600 /etc/samba/credentials/files
sudo chown root:root /etc/samba/credentials/files

Let us set the share to auto mount on reboot. to do this we will add the below to fstab

sudo vim /etc/fstab

#NETWORK SHARE
//192.168.1.3/Files /mnt/Files cifs credentials=/etc/samba/credentials/files,uid=1000,gid=1000,iocharset=utf8,_netdev,nofail,x-systemd.automount 0 0

[NOTE] make sure that your uid is 1000 if not update it to the correct value. You can confirm this by using the id command.

reload systemd

sudo systemdctl daemon-reload

If we run the below command it should come back with no errors and we should now be able to access the network share.

sudo mount -a 

## Terminal

We will be using ghostty Please see the ghostty article on the config I use.

sudo pacman -S ghostty

## Fonts

We need to install nerd font. I am using Terminess
Download the font

Link to font
https://github.com/ryanoasis/nerd-fonts/releases/download/v3.5.1/Terminus.zip

unzip Terminus.zip -d ~/Downloads/Terminus

mkdir -p ~/local/share/fonts

cp ~/Downloads/Terminus/*.ttf ~/.local/share/fonts/
cp ~/Downloads/Terminus/*.otf ~/.local/share/fonts/

fc-cache -fv

fc-list | grep -i "Terminess"

## Compsitor

We need to install picom to have transpatent background so we can see our cool background while in the terminal.

sudo pacman -S picom

## starship

We use starship because it looks cool? 

install
curl -sS https://starship.rs/install.sh | sh

We will make a starship directory and as a result we need to update where starship pulls the directory

mkdir ~/.config/starship/

We need to then edit our bashrc file and add the below

export STARSHIP_CONFIG="$HOME/.config/starship/starship.toml"
eval "$(starship init bash)"

