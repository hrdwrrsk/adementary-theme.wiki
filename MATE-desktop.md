**This page are for MATE desktop users, about "beta" state of MATE support**

**1. No Marco (metacity-2) theme**

Yes. It doesn't come with Marco (metacity-2) theme, but it will be added and based on rejected Tetra metacity-3 theme, which is originally to be used for Cinnamon support

**Workaround:**
- Use metacity window manager, because metacity now draws WM theme using `Gtk.HeaderBar` since 3.20 (make sure it's installed!)

`$ gsettings set org.mate.session.required-components windowmanager metacity`

**2. Still unfinished**

Help me finding bugs/glitches in MATE panel styling at Issues tab.