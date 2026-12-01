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

## python3

![image-20261130144954827](20261130-sweep-homebrew-legacy/image-20261130144954827.png)

```sh
# 安装新版本 Python3，推荐 3.12
$ sudo port install python312
```

## 参考资料
1. https://zoxide.org/zh/