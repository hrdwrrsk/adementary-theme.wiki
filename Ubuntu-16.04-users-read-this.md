**Ubuntu (GNOME) 16.04 uses gtk+ (and GNOME) 3.18. It's not supported, but don't worry! I created this page how to make this theme works on Ubuntu 16.04 LTS**

_**Warning: Don't use it with Unity7 desktop!**_

1. Add this PPA:

`# gnome3-staging ppa (Important): `
`sudo add-apt-repository ppa:gnome3-team/gnome3-staging``
`# Gtk 3.22 xenial backports: `
`sudo add-apt-repository ppa:ubuntu-desktop/gnome-3-24`

2. Update repostiory `sudo apt update`
3. Run `sudo apt dist-upgrade` to upgrade gnome3 packages.
4. Install this theme and activate it on `gnome-tweak-tool` and make sure User Themes shell extension is installed/enabled for gnome-shell theme.

**Alternative solution (if these doesn't work)**
1. Use `gnome3-staging` ppa (Important).
2. Install this theme, but rename `gtk-3.22` to `gtk-3.0` in Tetra theme directory (or symlink it)
3. Activate it on `gnome-tweak-tool`.