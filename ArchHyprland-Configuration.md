This page includes and specifies all the configuration files that are installed by the script. Some of these files have been created by [ML4W](https://www.ml4w.com/), hence you can find the references to him in some of those files. 

# Alacritty
The default terminal emulator is Alacritty and its configuration can be found in `~/.config/alacritty/` folder.

# Bash
The pre-defined `.bashrc` file is replaced by a new file that simply includes all the files contained in `~/.config/bashrc`. This allows you to define components such as aliases, startup commands, and more in a modular way.

**IMPORTANT NOTE:** Do not edit the `.bashrc` file directly. If you want to add something to the bashrc, simply create a new file or edit one of those already present.

# GTK 3 and GTK 4
These libraries also install both GTK 3 and GTK 4 used by the apps. You can change the style through the theme manager `nwg-look` or through the configuration files `~/.config/gtk-3.0`. I suggest you to use the theme editor rather than editing the configuration file, otherwise you have to reboot the system / logout to see the changes.

# Dotfiles
The `~/.config/dotfiles` folder contains the `cache` folder used to store temporary files (such as the blurred version of the current wallpaper used in wlogout), therefore there is nothing exciting to see there. On the other hand, the `scripts` folder contains some useful scripts used to perform fast operations:

* `update.sh`: It's a script used to check whether there are system and/or package updates available. This is used to update the waybar module.
* `install_updates.sh`: This script is automatically called whenever the waybar update module is clicked.
* `set_font.sh`: You can use this script to set a different font on all the system. If you need a more fine-grained font control, you can run the script using the flag `-m` which stands for "module" and pass one of the available modules (more informations running the script using the flag `-h`). 
* `screenshot.sh`: This script comes from the original ML4W repository, it's used to take a screenshot through grim.
* `set_gtk.sh`: This script is used to reload the GTK themes at Hyprland startup.

# Hyprland
The hyprland configuration folder is most important. Again, I divided the different configurations in multiple files, in this way it's easier find the needed configuration to be changed. All the configurations are stored in `~/.config/hypr`, then each single configuration can be edited going to `~/.config/hypr/configs`. I think that all the file names are explicative enough, therefore I'll not list them.

To better understand all of these configuration I strongly recommend you to check out the [Official Hyprland Wiki](https://wiki.hyprland.org/).

# Rofi
Rofi is the application launcher that is shipped with the repo, you can modify the configuration by modifying `~/.config/rofi/configuration.rasi`.

Check out the [Official Rofi Documentation](https://davatorium.github.io/rofi/).

![rofi-showcase](https://github.com/DanieleBertagnoli/LinuxDotfiles/blob/main/Images/rofi_showcase.jpg)

![rofi-showcase](https://github.com/DanieleBertagnoli/LinuxDotfiles/blob/main/Images/rofi_showcase_2.jpg)

# SDDM
Unlike the other modules, in the `~/.config/sddm` folder you can find two files that are not directly linked to the SDDM behavior. Indeed, even modifying these two files, SDDM will ignore these changes. 

* `theme.conf`: This file is the sugar-candy theme configuration file. If you modify this file, to apply the changes you must copy this file into `/usr/share/sddm/themes/sugar-candy` (use sudo as this folder is protected).
* `sddm.conf`: This file is the SDDM configuaration file, unless you want to change the theme, you probably won't touch this file. Just in case, modify the [Theme] value with the folder name of the new theme (it must be placed into `/usr/share/sddm/themes`). Once updated the file, copy it into `/etc/sddm.d`.

**IMPORTANT NOTE: Update one of the two files could brake SDDM, therefore once you logout a blank screen could be shown. Up to now I didn't find a solution to solve this issue, therefore I strongly suggest you to either don't touch the two files (unless you know what you are doing) or test it before rebooting the system**. To test the system you have to run:

```
sddm-greeter --test-mode --theme /usr/share/sddm/themes/YOUR_THEME_FOLDER
```

If SDDM is not showing and/or some messages are popping out, try to solve them before restarting the system.

![sddm-showcase](https://www.arcolinux.info/wp-content/uploads/2021/03/sugar-candy.jpg)
> This image has been taken from internet as the screenshot command cannot be executed when not logged in.

# Starship
Starship is used as prompt modifier, you can edit its configuration by updating `~/.config/starship.toml`.

Check out the [Official Starship Wiki](https://starship.rs/config/). Note that the colors used changes accordingly to pywal colors. If you want to prevent this behavior you have to edit the file `~/.config/bashrc/startup_commands.sh` and comment the line:

```
# Apply pywal colors to the terminal
cat ~/.cache/wal/sequences
```

You can also decide to remove starship, in that case just comment out the lines:

```
eval "$(starship init bash)"
```

# PyWal
PyWal is used to change the system colors based on your wallpaper. In the folder `~/.config/wal` you can find the templates used by pywal when a new wallpaper is chaged through the waybar widget (the waybar widget sets the wallpaper and calls as post command `set_wallpaper.sh` script defined in `~/.config/dotfiles/scripts`). You can adjust the saturation of the colors by editing the file `set_wallpaper.sh`, adding the flag `--saturation` to the line:

```
# Run pywal to change the color scheme
wal -q -i $wallpaper
```
Once generated the new color schemes, you find them in `~/.cache/wal` directory. Pywal automatically generates some color schemes and additionally uses the templates found in the `~/.config/wal/templates` folder for generating also custom color schemes.

Check out the [Official PyWal Documentation](https://github.com/dylanaraps/pywal).

# Waybar
Waybar is shipped with two pre-defined themes available in `~/.config/waybar`, both comes from the [original ML4W repo](https://github.com/mylinuxforwork/dotfiles/tree/main/share/dotfiles/.config/waybar). I simply removed many modules that I personally don't like and re-write some parts of them. The system automatically starts waybar at startup using the `launch.sh` script, you can also use it to reload it whenever you change the configuration files. You can create new modules by modifying the `modules.json` file or even create a new file by creating a new folder in `themes`. 

To modify the waybar configuration (i.e. the widget placing) just edit the `themes/config` file or create a new one. Be sure to modify also the `launch.sh` script that selects the configuration file and the theme.

# Wlogout
Wlogout module is used to provide a simple logout menu when pressing on the power button in the waybar. If you want to change the style of the menu, just edit the `style.css` file.

![wlogout-showcase](https://github.com/DanieleBertagnoli/LinuxDotfiles/blob/main/Images/wlogout_showcase.jpg)
