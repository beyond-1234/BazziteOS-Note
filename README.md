# Bazzite OS 踩坑记录

## 前言

硬件：

```
操作系统： Bazzite 43
内核版本： 6.17.7-ba25.fc43.x86_64 (64 位)
图形平台： Wayland
处理器： 16 × AMD Ryzen 7 8845HS w/ Radeon 780M Graphics
内存： 16 GiB 内存 
图形处理器 1： NVIDIA GeForce RTX 4060 Laptop GPU 8GB
图形处理器 2： AMD Radeon 780M Graphics
笔记本型号： Yilong15Pro Series GM5HG0A | 翼龙 15Pro
```


## 安装

根据官网的文档下载对应 IOS 进行安装即可

U盘刻录使用的是 Fedora Media Writer，U盘写入速度比 rufus、ventory 慢

Bazzite 支持 SecureBoot,在安装时根据官网文档上的视频进行配置就可以，跟我手边的 WinToGo 完全兼容，无需折腾


## 输入法

Bazzite OS 默认使用 fcitx5 ，在安装系统是选中文会自动添加中文输入法

安装成功后中文输入法不会默认启用，每次开机会弹窗提示

``` 
Fcitx 在 KDE Wayland 应由 KWin 启动从而使用 Wayland 输入法前端。这可以改善在 Wayland 下使用 Fcitx 的体验。您需要打开“系统设置” -> “虚拟键盘” 然后从中选择“Fcitx 5”。您也许同时还需要禁用那些启动输入法的工具，例如 Fedora 上的 imsettings，或者 Debian/Ubuntu 上的 im-config。更多信息请参见 https://fcitx-im.org/wiki/Using_Fcitx_5_on_Wayland#KDE_Plasma
``` 

根据这篇帖子进行配置即可(https://tieba.baidu.com/p/10368950077#)

步骤：

1. 需要执行命令
```
kwriteconfig5 --file ~/.config/kwinrc --group Wayland --key InputMethod /usr/share/applications/org.fcitx.Fcitx5.desktop
```

2. 需要修改 `~/.config/kwinrc` 文件，正确配置如下

```
[Desktops]
Id_1=64673c17-ebd3-445e-a127-4539fe5be50b
Number=1
Rows=1

[Tiling]
padding=4

[Tiling][64673c17-ebd3-445e-a127-4539fe5be50b][65c5c6d9-639e-48fd-b6e5-3932fa7178a2]
tiles={"layoutDirection":"horizontal","tiles":[{"width":0.25},{"width":0.5},{"width":0.25}]}

[Wayland]
InputMethod=/usr/share/applications/org.fcitx.Fcitx5.desktop
VirtualKeyboardEnabled=true

[Xwayland]
Scale=1.3

```

需要确保`[Wayland]`小节拥有如下配置

```
[Wayland]
InputMethod=/usr/share/applications/org.fcitx.Fcitx5.desktop
VirtualKeyboardEnabled=true
```

## 科学上网

采用V2raya方案，使用`rpm-ostree`进行安装，感谢Houge的指导

官方文档(https://v2raya.org/docs/prologue/installation/redhat/#%E6%B7%BB%E5%8A%A0copr%E8%BD%AF%E4%BB%B6%E4%BB%93%E5%BA%93%E5%88%B0%E7%B3%BB%E7%BB%9F)

步骤：

1. 添加COPR软件仓库到系统
``` 
sudo curl -Lo /etc/yum.repos.d/_copr:copr.fedorainfracloud.org:zhullyb:v2rayA.repo \
  https://copr.fedorainfracloud.org/coprs/zhullyb/v2rayA/repo/fedora-$(rpm -E %fedora)/zhullyb-v2rayA-fedora-$(rpm -E %fedora).repo
``` 

2. 安装v2rayA

``` 
sudo rpm-ostree install v2raya
``` 

文档中写需要安装 `v2ray-core` 内核，目前这个包应该已经改名为`v2ray`了，安装`v2raya`会自动安装相关的包

3. 重启系统以生效

官网文档中描述 `使用以下命令将修改应用到当前系统中` 可以实时生效而不重启，但我执行报错无法对文件夹执行更新操作

```
sudo rpm-ostree ex apply-live --allow-replacement
``` 

4. 设置开机自启动，并且现在开始运行
```
sudo systemctl enable --now v2raya.service
```
