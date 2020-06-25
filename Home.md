Welcome to the konsole-varwidth wiki!

Linux Terminals like Konsole, GTK terminal , LXterminal , Tilix, Terminator etc use VTE virtual terminal emulator package. VTE for legacy reasons support only fixed width fonts (monospace). This is the reason why variable width fonts are rendered ugly or non legible in terminal applications. Search for "variable width fonts linux terminal" , you will find many discussions and questions around this topic . tldr; no active work or support planned for variable width fonts in linux terminals , (that I know at the day of this wiki post). 

I work on [pytamil](https://github.com/srix/pytamil), a python library and I extensively use terminals. So I looked for solutions and hacks consolidating what I learnt here. Headsup [konsole-varwidth](https://github.com/srix/konsole-varwidth)  is one solution.

# List of Terminals that supports variable width fonts:
* KDE Konsole Terminal , version 17.12.3 (and may be previous versions)

# List of Terminals that doesnot support variable width fonts:
* Konsole (except for 17.12.3 and previous versions)
* GTK terminal
* LXterminal 
* Tilix
* Terminator
* hyper
* mlterm

# Hacks to get Terminal with variable width font support
### KDE Konsole Terminal , version 17.12.3 only on Kubuntu/Ubuntu 18.04 Virtualbox
Tested . works. ofcourse you need to SSH from the Konsole app on the VM to your host machine (can be local or remote)

### KDE Konsole Terminal , version 17.12.3 only as snap application. Ergo! this project [konsole-varwidth](https://github.com/srix/konsole-varwidth)
Tested on Kubuntu 20.04 . Works. Rendering is clear. You need to SSH from the Konsole app on the VM to your host machine (can be local or remote). This is because snap apps are watered down virtual machines and may not have all the packages on the host machines.

But I faced challenges with IME input . Ubuntu uses IBus for typing non latin languages like Indic (Tamil, Hindi etc), Chinese, Korean. I am hoping IBus should work on Konsole Snap [[1]](https://forum.snapcraft.io/t/ibus-input-method-not-available-in-qt5-applications/11712) . Not able to test it. I use Kubuntu + Fcitx for typing Tamil (could not get [KDE and Ibus work on 20.04](https://forum.mxlinux.org/viewtopic.php?t=54506) ). Snap support of Fcitx is not good or doesnot exist

### using Jupyter notebook
jupyter notebook renders var-width font correctly. you can execute shell commands using [! operator](https://stackoverflow.com/questions/38694081/executing-terminal-commands-in-jupyter-notebook).


### Terminal with high value for cell spacing. this makes the variable width fonts legible but regular fonts (English) look too much spaced out
This is not elegant. but if you var-width terminal for a short period of time, start with this. open your favourite terminal application, open settings and increase the cell spacing to higher value until the var-width font is legible. 
