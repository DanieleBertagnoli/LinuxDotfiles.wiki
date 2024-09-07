This page includes and specifies all the configuration files that are installed by the script. Some of these files have been created by [ML4W](https://www.ml4w.com/), hence you can find the references to him in some of those files. 

# Alacritty
The default terminal emulator is Alacritty and its configuration can be found in `~/.config/alacritty/` folder.

# Bash
The pre-defined `.bashrc` file is replaced by a new file that simply includes all the files contained in `~/.config/bashrc`. This allows you to define components such as aliases, startup commands, and more in a modular way.

If you want to add something to the bashrc, simply create a new file or edit one of those already present.

# GTK 3 and GTK 4
These libraries also install both GTK 3 and GTK 4 used by the apps. You can change the style through the theme manager `nwg-look` or through the configuration files `~/.config/gtk-3.0`. I suggest you to use the theme editor rather than editing the configuration file, otherwise you have to reboot the system / logout to see the changes.

# Hyprland
The hyprland configuration folder is most important. Again, I divided the different configurations in multiple files, in this way it's easier find the needed configuration to be changed. All the configurations are stored in `~/.config/hypr`, then each single configuration can be edited going to `~/.config/hypr/configs`.

**IMPORTANT NOTE:** Do not edit the `.bashrc` file directly.