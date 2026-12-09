---
title: Reaper Linux安装中文语言包并解决字体缺失问题
date: 2026-12-09T17:06:32+08:00
categories:
  - 软件
tags:
  - Linux
  - Reaper
  - DAW
  - 字体
---

Reaper有官方Linux版本，但是默认是英文。本文章将介绍如何对其进行汉化，并解决在汉化后中文文本变成方块（字体缺失）的问题。

## 汉化

首选[光栅组编撰的汉化包](https://blog.raster.team/posts/tools/reaper__chinese-simplifiedreaperlangpack/)，因为其在持续更新，有纯文本和emoji两种方案可选，但是实测emoji在绝大多情况下都没有字体支持，显示的是方块字，还是使用纯文本的比较好。

另外一个选项是[来自REAPER中文社区的汉化项目](https://github.com/REAPER-CN/ReaperLangPack-zh_CN)，是一个很有年头的中文语言包，可以按照README下载安装。

安装有两种方式，一种是用Reaper打开该文件（或者把该文件拖到Reaper的窗口里），会直接弹出窗口问你要不要安装字体包，确定然后重启Reaper即可。

另外一种是将文件放在`~/.config/REAPER/LangPack`文件夹下（没有就新建这个文件夹），然后打开Reaper，在Option-Preferences-General中的Language下拉框中选中中文字体，随后重启Reaper就行了。

## 字体配置

重启后很有可能会遇到界面几乎全部变成方块字的情况，这种情况下多半是字体没有设置好。编辑`~/.config/fontconfig/conf.d/10-reaper.conf`（这种是drop-in配置方式，如果没有这个目录可以自己创建）：

```xml ~/.config/fontconfig/conf.d/10-reaper.conf
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
 <match target="pattern">
  <test name="prgname">
   <string>reaper</string>
  </test>
  <edit mode="assign" name="family">
   <string>Noto Sans CJK SC</string>
  </edit>
 </match>
 <dir>~/.local/share/fonts</dir>
</fontconfig>
```

如果你愿意的话，也可以将`Noto Sans CJK SC`换成其他你喜欢的中文字体。

然后重新打开Reaper，中文就全部回来了。