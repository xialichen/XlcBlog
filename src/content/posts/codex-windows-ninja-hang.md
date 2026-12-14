---
title: 'Ninja 卡在第一步？我在 Windows 上切换了 Codex 沙箱'
description: '构建命令已经退出，Ninja 却还在等。用一条 echo 排查 Windows 命名管道问题，再用 elevated 沙箱验证解决办法。'
date: 2026-12-14
category: '技术'
tags: ['Codex', 'Windows', 'Ninja', 'CMake']
draft: false
sample: false
---

在 Windows 上用 Codex 构建 Ninja 项目时，我遇到了一个很难判断该等多久的问题。构建没有报错，进度也不再更新。后来我把 Codex 的 Windows 沙箱切换到 `elevated`，再跑构建，挂起现象就没有出现了。

排查时最有用的线索来自 [Codex 的一份 GitHub 报告 #57122](https://github.com/openai/codex/issues/57122)。报告里，**Ninja 等待的那条命令早已执行完毕**。这也解释了为什么看起来像编译卡死，却找不到还在工作的编译器进程。

## 我改了哪项配置

打开 `%USERPROFILE%\.codex\config.toml`，找到 `[windows]` 下的 `sandbox`，改成下面这样。如果已经有这个配置段，直接改原来的值即可。

```toml
[windows]
sandbox = "elevated"
```

这里有个容易忽略的细节。如果客户端会优先选择 MXC，上面的设置可能只决定回退时用哪个沙箱。为了明确测试 `elevated`，可以在同一个文件的 `[features]` 段里暂时关闭自动优先选择 MXC。

```toml
[features]
prefer_mxc = false
```

重新启动 Codex。首次设置可能会弹出 Windows 的管理员授权窗口。Codex 需要这次授权来创建低权限沙箱账户、配置文件访问权限和防火墙规则。之后在沙箱里执行的编译命令仍然使用普通权限，可以保留原来的 `workspace-write` 设置。

验证时，记得挑一个确实需要重新编译的目标。假如 Ninja 只打印了 `no work to do`，这次构建根本没启动子进程，也就没走到可能挂起的那一步。

## 用一条 echo 把编译器排除掉

如果你也碰到了类似现象，可以先在空目录里新建一个 `build.ninja`，写入下面三行。第二行开头有两个空格。

```text
rule probe
  command = cmd.exe /d /c echo done > result.txt
build result.txt: probe
```

先在普通 PowerShell 中进入这个目录，运行以下命令。

```powershell
ninja -v
Get-Content .\result.txt
```

正常情况下，Ninja 很快就会退出，文件内容为 `done`。接着删除刚生成的文件，让 Ninja 下次必须重新执行这条命令。在支持以下参数的 Codex CLI 中，可以为单次测试指定沙箱，无需反复修改全局配置。

```powershell
Remove-Item .\result.txt
codex -c windows.sandbox=unelevated -c features.prefer_mxc=false sandbox --permission-profile :workspace -- ninja -v
```

如果命令迟迟不返回，另开一个终端看看 `result.txt`。**文件里已经有了 `done`，但 Ninja 仍不退出**，这就把问题缩小到了一个很有用的范围。整个例子没用 CMake、编译器或链接器，连并行任务都只有一个。

按 Ctrl+C 停止挂起的测试，确认进程退出后，再做一次对照。

```powershell
Remove-Item .\result.txt -ErrorAction SilentlyContinue
codex -c windows.sandbox=elevated -c features.prefer_mxc=false sandbox --permission-profile :workspace -- ninja -v
$LASTEXITCODE
```

如果这次能生成文件、返回提示符且退出码为 `0`，再回到原项目复测。若两种沙箱都能正常完成这个小例子，单凭构建超时还不能断定是同一个问题。

## 为什么命令执行完了，Ninja 还在等

根据 [#57122 的独立复现](https://github.com/openai/codex/issues/57122)，Windows 版 Ninja 使用命名管道收集子进程输出，并通过 I/O 完成端口接收通知。问题出在一个很反直觉的地方。沙箱里的进程成功创建了管道，随后尝试打开这条管道的另一端时，Windows 却返回了 `ERROR_ACCESS_DENIED`。

`unelevated` 使用从当前用户派生的受限访问令牌。报告作者把失败追踪到管道的默认访问权限上。即使创建者和访问者是同一个进程，打开管道时仍要通过权限检查。管道连接没有按预期完成，Ninja 也就一直等不到预期的通知。

这时把并行度调成 `-j1` 也未必有用。上面的例子只有一条命令，依然需要这条管道。延长超时时间也只会让人多等一会儿。

## 官方推荐 MXC，为什么我这里用 elevated

[Codex 的 Windows 沙箱文档](https://developers.openai.com/codex/windows/) 推荐兼容设备优先使用 MXC。若想单独试它，可以在同一个测试目录里删除输出文件后再运行一次。

```powershell
Remove-Item .\result.txt -ErrorAction SilentlyContinue
codex -c windows.sandbox=mxc sandbox --include-managed-config --permission-profile :workspace -- ninja -v
```

显式指定 MXC 时，设备不支持或策略不允许都会导致启动失败。只有沙箱成功启动，才谈得上验证 Ninja 的兼容性。

我这次选择 `elevated` 有两个依据。[Codex PR #20270](https://github.com/openai/codex/pull/20270) 专门修复过这种沙箱的命名管道访问问题，而且我自己的项目切换后也没有再挂起。至于 MXC 能否解决同一个问题，我还没有实测结论。

如果你在 MXC 下已经能顺利构建，保持现状就好。遇到类似挂起时，我会先看那条命令有没有留下输出文件。一个只有四个字母的 `done`，比再等十分钟更能说明问题。
