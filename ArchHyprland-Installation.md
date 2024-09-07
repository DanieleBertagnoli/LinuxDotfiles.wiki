Install the dotfiles is simple. Just come the GitHub repository:

```
git clone https://github.com/DanieleBertagnoli/LinuxDotfiles.git
```

and then, run the installtion script:
```
cd LinuxDotfiles/ArchHyprland
./install.sh
```

These are the high-level steps performed by the script:
1. The script will first install all the needed packages, be sure that at the end of this step all of those have been installed, it may happen that some package is not installed or the installtion returns some error. 
2. Once installed all the packages, all the configurations are copied into `~/.config` directory (most of the packages uses that folder to keep all the configurations).
3. SDDM then is enabled and set as login manager.
4. Lastly, the script will eventually install all the NVIDIA pacakges needed.