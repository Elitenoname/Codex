# i3wm set up and config.

## additional packages.
we need feh for background. We will set that here because if we c hange to other DEs or even WMs the config to set background can change.

sudo pacman -S feh
sudo pacman -S flameshot

## What was added

We change the terminal to be ghotty.

We set feh to auto load
[NOTES] Plan to make a script to pick different images for desktop

We set our font to terminess. This was installed as part of the post install.

We set nm-applet to run as well. because we are on wifi this helps with network connections.

We set picom to auto start as well. We do this here because if we change DEs  or WMs this could be different and not needed.

We add mod shit p key binding for taking screenshots. This requires flameshot.

