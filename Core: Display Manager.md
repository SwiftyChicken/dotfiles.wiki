# Display Manager ([Ly](https://github.com/nullgemm/ly))

## About
It's a minimalistic display manager that's simple to setup and use.

## Packages
- ### required:
	- [ly](https://github.com/nullgemm/ly)
- ### alternative:
	- [ly-reloaded](https://github.com/SartoxSoftware/ly-reloaded)
- ### optional:
	- [terminus-font](https://archlinux.org/packages/community/any/terminus-font/)

## Installation
### main setup:
Just download the [ly package](https://aur.archlinux.org/packages/ly/) from the [AUR](https://aur.archlinux.org/), first.
I recommend you using an AUR helper like [yay](https://github.com/Jguer/yay#installation), to help install and manage it's updates.

```sh
yay -S ly
```

Then enable the service

```sh
sudo systemctl enable ly.service
```

If you need to switch between ttys after Ly's start you also have to
disable getty on Ly's tty to prevent "login" from spawning on top of it

```sh
sudo systemctl disable getty@tty2.service
```
_source: [Ly ReadMe](https://github.com/nullgemm/ly/blob/master/readme.md)_

### change back-, foreground color & font:
Ly is basically an application that runs on your tty (in this case tty2) after startup.
This will have the disadvantage of ly having to inherit the back-,foreground and font of the tty it's running on.\
Luckily, you can fix this with a "hack":
We will simply need to change the font and colors of the tty before ly is ran by systemd.
To do this we will need to edit the service file of ly with [this example file](https://github.com/SwiftyChicken/dotfiles/blob/master/root/lib/systemd/system/ly.service).

```sh
sudo mv  ~/dotfiles/blob/master/root/lib/systemd/system/ly.service /lib/systemd/system/ly.service
```
You can also edit the ly.service file manually.
Just add the command that you want to execute before that ly start up after `ExecStartPre=`, under `[Service]`. \
Also don't forget to use the full path name of the command that you wish to execute.

### run xinitrc as desktop session:
<++>

## Troubleshoot
### The font is too small:
The font is based on the font used by your tty.
Meaning you should should install a tty font with a bigger size like terminus-font.
You could try the font first out, in a tty (to enter one just <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F1-6</kbd> or <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Fn</kbd>+<kbd>F1-6<F2></kbd>) with the following commands: \
First check the available tty fonts on your system:

```sh
ls /usr/share/kbd/consolefonts | grep \.gz |sed 's/\..*//'
```
To try the font out
```sh
setfont <font-name>
```
I recommend installing [terminus-font](https://archlinux.org/packages/community/any/terminus-font/) from the Arch Repo.
Only if you're looking for a bigger font, of course. 

Once you have found your desired font. I recommend modifying the ly.service instead of [editing the /etc/vconsole.conf file](https://wiki.archlinux.org/title/Linux_console#Persistent_configuration) like shown in the Arch Wiki.
The reason being, that it isn't as consistent.
It sometimes set the right font and it sometimes don't. \
That's why suggest running the `setfont` command before ly is executed.
Like in my [ly.service](https://github.com/SwiftyChicken/dotfiles/blob/master/root/lib/systemd/system/ly.service) file:
```sh
...
[Service]
...
ExecStartPre=/usr/bin/setfont ter-122b
...
```
