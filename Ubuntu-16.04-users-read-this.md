**Ubuntu (GNOME) 16.04 uses gtk+ (and GNOME) 3.18. It's not supported, but don't worry! I created this page how to make this theme works on Ubuntu 16.04 LTS**

_**Warning: Don't use it with Unity7 desktop!**_

1. Add this PPA:
- gnome3-staging ppa (Important):
> `sudo add-apt-repository ppa:gnome3-team/gnome3-staging`

- sassc ppa (sassc is NOT AVAILABLE in Ubuntu 16.04 repository)
> `sudo add-apt-repository ppa:fossfreedom/arc-gtk-theme-daily` **(Arc theme ppa, but it has sassc and libsass package for 16.04)**

2. Update repostiory 
> `sudo apt update`
3. Install `sassc`
> `sudo apt install sassc` 
4. Run `sudo apt dist-upgrade` to upgrade gnome3 packages.
5. Install this theme and activate it on `gnome-tweak-tool` and make sure User Themes shell extension is installed/enabled for gnome-shell theme.

**Some Additional Notes**
- This trick also affects for Xubuntu 16.04 users, but upgrade libgtk-3.0 package only. However, Xubuntu 16.04 still use Thunar filemanager Gtk2 version, which is not supported but I will rework gtk2 menubar/toolbar styling first before I making a Thunar gtk2 theming