# 拟声的版本/分支下载选择和区别

## 下载官网
- [下载官网](https://download.music.bool.run/)
- 您也可以在一些应用商店上下载拟声，但和官网下载到的是`有区别的`，最主要的区别在于官网版拥有B站插件，可播放、导入、搜索B站的视频和歌曲，而在应用商店上下载的拟声并没有该插件！
- 历史版本下载，如果需要旧版本，可前往 [下载官网](https://download.music.bool.run/)，然后点击版本号即可选择旧版本

## 安卓
- **完整版**
  - 最低支持安卓7.0；功能完整，积极更新维护。
  - 该版本还区分了CPU架构，您可以逐个尝试安装运行，如果无法安装或闪退再尝试其他的：
    - **arm64**；绝大多数时候的选择，优先尝试它，如果无法安装或闪退再尝试其他架构
    - arm32；一般用于旧手机；尽管arm64架构的新设备也能运行这个，但性能会差很多
    - x86_64；一般用于模拟器和一些旧平板
- **安卓5支持版**
  - 最低支持安卓5.x；为了适配安卓5.x而移除了一些功能，并替换了一些兼容性更好但性能或功能差的组件进去，因此**除非完整版无法使用，否则不建议使用该版本**。
- **安卓4支持版**
  - 最低支持安卓4.x；该版本已经很久未更新，为了适配安卓4.x而移除了一些功能，并替换了一些兼容性更好但性能或功能差的组件进去，因此**除非完整版无法使用，否则不建议使用该版本**。
- **车机、电视、平板**
  - 一般这些设备都是安卓系统，拟声支持自适应横竖屏，直接**下载安装安卓版拟声安装包**即可。

## ios
- 支持 arm64 ios 15.0 或更高
- 已提供未签名安装包下载，您需要自行搜索`Bili`、`抖音`、或询问AI如何安装。相关搜索关键词：`越狱或连接电脑安装未签名ipa安装包`
- 拟声历史版本中：
  - 0.86.8 可支持 `arm64 ios 13.0` 或更高，后续版本不再支持 < 15.0
  - 0.81.7 可支持 `arm64 ios 12.1` 或更高，后续版本不再支持 < 13.0

## windows
- 支持 x86_64 Win10/Win11
  - 支持悬浮歌词：`歌词弹幕`、`桌面歌词`
- 部分安全软件可能会报毒，只要确定是在**拟声官网**下载的就不用担心。

## macos
- 支持 arm64 Macos 12.0 或更高
  - 支持悬浮歌词：`歌词弹幕`、`桌面歌词`
- 拟声历史版本中：
  - 0.86.8 可支持 `arm64 Macos 11.0` 或更高，后续版本不再支持 < macos 12 
  - 0.81.7 可支持 `arm64/x86_64 Macos 11.0` 或更高，后续版本移除了 Intel x86 支持

## linux
- 支持 x86_64；对于Ubuntu需要 Ubuntu 20 或更高
  - 支持`mpris`媒体通知和歌词
  - 支持悬浮歌词：`歌词弹幕`、`桌面歌词`，在 Wayland 环境，悬浮歌词等功能的兼容性可能因合成器而异
  - 已经打包成`AppImage`，下载后直接双击运行，或者在命令行 ./{拟声程序包名称} 即可运行:
```sh
# 添加可执行权限
chmod +x Musicxx.AppImage
# 启动拟声
./Musicxx.AppImage
```
- 需要先安装依赖包：`libgtk-3-0`、`libblkid1`、`liblzma5`、`libfuse2`，建议让 AI Agent 自动解决

### Ubuntu 安装 Musicxx
- 拟声已根据 Ubuntu 20 系统打包了依赖库，从拟声 0.82.7 版本开始，可以直接在 Ubuntu20 系统上直接运行，不需要额外安装依赖库
- Ubuntu 用户可以使用以下命令:
```sh
sudo apt install libgtk-3-0 libblkid1 liblzma5 libfuse2
```

### Arch Linux 安装 Musicxx
1. 安装依赖
```sh
sudo pacman -S --needed gtk3 util-linux-libs xz fuse2
```
- 如果系统长时间未更新，建议在安装依赖的同时升级系统，以避免部分升级导致的兼容性问题：
```sh
sudo pacman -Syu --needed gtk3 util-linux-libs xz fuse2
```

2. 下载拟声
- [前往拟声官方下载页面](https://download.music.bool.run/)，下载 `Linux x86_64` 版本
- 把 AppImage 文件统一存放在 `~/Applications` 目录中:
```sh
# 创建 Applications 目录
mkdir -p ~/Applications
```
- 假设下载的文件名为 Musicxx.AppImage，且位于 ~/Downloads 目录，可执行以下命令把文件移到 Applications 内:
  - 注意：实际下载的 AppImage 文件名可能包含版本号，可以把文件名修改为 Musicxx.AppImage , 方便管理和维护.
```sh
mv ~/Downloads/Musicxx.AppImage ~/Applications/Musicxx.AppImage
# 赋予执行权限
chmod +x ~/Applications/Musicxx.AppImage
# 启动拟声
~/Applications/Musicxx.AppImage
```

3. 配置应用图标（可选）
- 创建用户图标目录：
```sh
mkdir -p ~/.local/share/icons
```
- 从拟声官网下载 Logo：
```sh
curl -fL https://blog.music.bool.run/images/musicxx-glass-blue.png \
    -o ~/.local/share/icons/musicxx.png
```

4. 创建桌面应用启动器（可选）
- 为了使拟声能够出现在 KDE、GNOME、Fuzzel、Wofi 等应用菜单或启动器中，可以创建 .desktop 文件。执行以下命令（兼容 Bash、Zsh 和 Fish）：
```sh
mkdir -p ~/.local/share/applications

printf '%s\n' \
    '[Desktop Entry]' \
    'Name=Musicxx' \
    'Name[zh_CN]=拟声' \
    'Comment=Music Player' \
    "Exec=$HOME/Applications/Musicxx.AppImage" \
    "Icon=$HOME/.local/share/icons/musicxx.png" \
    'Terminal=false' \
    'Type=Application' \
    'Categories=AudioVideo;Audio;Player;' \
    > ~/.local/share/applications/musicxx.desktop
```
- 完成后，即可通过应用启动器搜索 Musicxx 或拟声来启动程序。
- 如果未下载图标，也可以将 Icon 设置为 multimedia-player，使用系统图标主题中的通用播放器图标。

5. 更新拟声
- 由于 AppImage 不受 Pacman 管理，因此需要手动更新程序本体。
- **退出拟声**，然后从官网下载新版本，替换原来的 AppImage 文件：
```sh
mv -i ~/Downloads/Musicxx.AppImage ~/Applications/Musicxx.AppImage

chmod +x ~/Applications/Musicxx.AppImage
```
- 保持文件路径不变，即可继续使用之前创建的应用启动器和图标，无需重新配置。
- 系统依赖可以通过 Pacman 统一更新：
```sh
sudo pacman -Syu
```

6. 卸载拟声
- 清理数据并删除 AppImage:
```sh
# 清理拟声的 数据、缓存 目录
~/Applications/Musicxx.AppImage --clean

rm ~/Applications/Musicxx.AppImage
```
- 删除桌面启动器及图标：
```sh
rm ~/.local/share/applications/musicxx.desktop
rm ~/.local/share/icons/musicxx.png
```

7. 命令行调用
- 拟声还可以通过命令行调用，通过命令行可控制和读取拟声的状态，方便 AI 控制，或是编写自动脚本和程序交互；适用于 `windows`/`macos`/`linux`
- 文档见 [musicxx 对外接口](https://github.com/coolight7/musicxx_extern_plugin/blob/main/docs/musicxx-interfaces.md) 包含 deeplink链接、启动参数、命令行、MCP、HTTP 服务

## 鸿蒙
- 敬请期待