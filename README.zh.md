# ACE Debian Bookworm

# [English](README.md)


琥珀兼容环境是一款基于bubblewrap的容器化应用打包和分发方案。

书虫兼容模式用极为轻量的容器方案让你可以在几乎任何的Linux发行版上运行一个`Debian 12`容器。在`Appimage`应用无法启动或者打包的时候，使用书虫兼容模式来打包可以让你在使用最新的环境的同时在更多的发行版上运行，是一个很好的选择

 **首次安装后请注销或重启以展示启动器入口** 

请使用 `git clone --recurse-submodules` 来获取

## 安装指南 （Debian/Fedora/Arch)


分享链接：https://mirrors.sdu.edu.cn/spark-store/amber-ce/  或者  https://share.spark-app.store/index.php?share/folder&user=1&sid=Ua5mg4sP

Ubuntu 18.04 需要安装 https://packages.debian.org/buster/bubblewrap 

Arch：`yay -S amber-ce-bookworm`

使用方法：在宿主机使用 bookworm-run 进入环境，亦可直接在 bookworm-run 后添加要执行的指令

## ACE x86

仅适用于龙芯新世界发行版（deepin/debian/AOSC OS)

安装后可在龙芯上依赖 LATX 运行一个 amd64 Debian Bookworm

使用方法： bookworm-run-x86 

https://mirrors.sdu.edu.cn/spark-store/amber-ce/  或者 https://share.spark-app.store/index.php?share/folder&user=1&sid=Ua5mg4sP

---


## 从源代码构建指南



### Debian

```
apt build-dep .
dpkg-buildpackage -us -uc -b 
```

### Fedora

请前往 https://gitee.com/amber-ce/ace-rpm

### Arch

`yay -S amber-ce-bookworm`

---

Single Build: 

cp -r src/ pkg/
./build-pkg.sh pkg/