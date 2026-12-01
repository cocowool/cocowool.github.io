---
title: 更换 Homebrew 带来的问题处理
date: 2026-11-30 14:47:31
keywords: Homebrew, MacPorts, autojump, python3
category: Mac
description: 在我的 Monterey系统上，从 Homebrew 切换到 MacPorts 解决了我安装软件慢或者失败的问题，同时也带来了一些历史软件失效的问题。
---

删除 Homebrew 的后遗症体现出来了，先是在终端命令行中 `j` 命令快捷跳转文件夹不好用了，还有一个问题发现原来的 python 依赖包和 pip 都不能正常用了，下面逐项说一下原因和修复方式。

## autojump

之前的 `j` 命令应该是用 `autojump` 支持的，而 autojump 是用 Homebrew 安装，应该是默认安装到了 `/usr/local` 目录下，我在上次删除 Homebrew，切换到 MacPorts 时，删除了相关的文件夹，这就导致了 autojump 不再可用。

想恢复 autojump 的时候，问了下大模型，千问推荐使用 Zoxide 替代。

在 Zoxide 的界面上看了介绍和对比，就决定切换到 Zoxide 上来，同时仍保留 `j` 的快捷命令。

![image-20261201174827537](20261130-sweep-homebrew-legacy/image-20261201174827537.png)

安装和配置很简单。

```sh
# port 命令安装 zoxide
$ sudo port install zoxide
# 在 .zshrc 中初始化并绑定命令 j
# eval "$(zoxide init zsh --cmd j)"
```

## python3

另外遇到的一个问题是在执行一个常用的 Python 脚本时，报错提示缺依赖。尝试切换到 venv 环境后，还是提示有依赖缺少的问题。

![image-20261130144954827](20261130-sweep-homebrew-legacy/image-20261130144954827.png)

这应该是 Homebrew 安装的 Python 被删除之后，使用了系统自带的 Python 3.8 的版本，自带 Python 的依赖找不到就是正常的。为此我用 MacPorts 重新安装了 Python，并设置了新的虚拟环境。

```sh
# 安装新版本 Python3，推荐 3.12
$ sudo port install python312
# 设置新的 venv 环境
$ python3 -m venv ~/Library/Python/312venv
# 激活环境
$ source ~/Library/Python/312venv/bin/activate
```

补充这两个环境的过程，MacPorts 下载安装很快，没有出现报错的情况。另外有了大模型的协助，这类很基础的问题很快就能解决，甚至用 WorkBuddy 都能够自动修复。

是不是我可以将这台电脑的配置写成一个 Prompt，等切换下一台电脑时，直接让 AI Agent 帮我配置好一切？

下次换电脑真的可以这样试一试。

## 参考资料
1. https://zoxide.org/zh/