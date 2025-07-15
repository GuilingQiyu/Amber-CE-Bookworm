


# Bookworm compatibility mode

# [中文](README.zh.md)

Bookworm compatibility mode is a part of `Amber Compatability Environment(ACE)`

Amber Compatability Environment is a container app packaging and distributing solution.

With the help of bubblewrap, a super tiny container solution, you can run a `Debian 12` container in almost every linux distrobution. When you can not launch or pack an `Appimage` App, using Bookworm compatibility mode can allow you to pack the app in a newer environment and also be able to run on more distrobutions. It is a good choice! 

 **You need to logout or reboot your computer to show the entries in launcher app list if it's your first time using ACE.** 

Please use `git clone --recurse-submodules` to obtain the env


## Install Guide（Debian/Fedora/Arch)

Share Link：https://mirrors.sdu.edu.cn/spark-store/amber-ce/  or  https://share.spark-app.store/index.php?share/folder&user=1&sid=Ua5mg4sP

Ubuntu 18.04 Need install https://packages.debian.org/buster/bubblewrap

Arch: `yay -S amber-ce-bookworm`

Usage: Run `bookworm-run` in host OS. You can also add command direct after `bookworm-run`


## ACE x86

Only capable with ABI2 Distros（deepin/debian/AOSC OS)

Run an amd64 Debian Bookworm container via LATX

Command： bookworm-run-x86 

https://mirrors.sdu.edu.cn/spark-store/amber-ce/  or https://share.spark-app.store/index.php?share/folder&user=1&sid=Ua5mg4sP

---


## Build From.Source

### Debian

```
apt build-dep .
dpkg-buildpackage -us -uc -b 
```

### Fedora

See https://gitee.com/amber-ce/ace-rpm

### Arch

`yay -S amber-ce-bookworm`
