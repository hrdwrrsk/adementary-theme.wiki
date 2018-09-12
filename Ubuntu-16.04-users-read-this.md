**Ubuntu (GNOME) 16.04 uses gtk+ (and GNOME) 3.18. It's not supported, but don't worry! I created this page how to make this theme works on Ubuntu 16.04 LTS**

_**Warning: Don't use it with Unity7 desktop!**_

1. Add this PPA:

`# gnome3-staging ppa (Important): 
sudo add-apt-repository ppa:gnome3-team/gnome3-staging`

`# Gtk 3.22 xenial backports: 
sudo add-apt-repository ppa:ubuntu-desktop/gnome-3-24`

2. Update repostiory `sudo apt update`

3. Run `sudo apt dist-upgrade` to upgrade gnome3 packages.