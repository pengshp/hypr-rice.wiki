Fcitx5输入法的激活快捷键默认为 `Ctrl+Space` ,每次需要按两个按键，比较麻烦。而且会与`neovim`中的一些按键绑定冲突，`Caps Lock`作为一个使用频率不高的按键，适合用来映射为Fcitx5输入法的激活快捷键。要将Caps Lock键的功能从切换大小写改为切换fcitx5输入法，你可以通过修改键盘映射和使用fcitx5的配置来实现。以下是详细的步骤：

## 1. 修改键盘映射
首先，你需要将`Caps Lock`键映射为一个可以被fcitx5识别的键。
```bash
$ vim ~/.config/hypr/hyprland.conf
input {
    kb_options = caps:ctrl_modifier
}
```
## 2. 配置fcitx5以使用新的按键
接下来，你需要配置fcitx5以使用这个新的按键来切换输入法。

打开fcitx5配置界面
配置输入法切换键
在fcitx5配置工具中，按照以下步骤进行配置：

切换到“全局配置”：在配置工具的主界面，选择“全局配置”。
找到“切换输入法”的快捷键设置：在“全局配置”中，找到“切换输入法”的快捷键设置。
设置新的快捷键：
点击当前的快捷键设置，然后按下你希望设置为切换输入法的键（在这个例子中是Caps Lock，但现在它被映射为Control键）。
你可能需要按下`Caps Lock`键（现在实际上是Control键）和其他一个键（如Space）来设置一个组合键。
## 3. 重启系统或重新登录
为了确保所有更改生效，重启系统或重新登录。重启 `Fcitx5` 输入法

通过以上步骤，你就可以成功将Caps Lock键的功能从切换大小写改为切换fcitx5输入法。
可使用下面的命令查看所有Caps Lock 键的可设置项
```bash
$ cat /usr/share/X11/xkb/rules/base.lst |rg caps
caps:ctrl_modifier   Make Caps Lock act as an additional Ctrl modifier, but keep identifying as Caps Lock
```

Ref: <https://wiki.hyprland.org/Configuring/Uncommon-tips--tricks/>