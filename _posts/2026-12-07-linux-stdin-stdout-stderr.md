---
layout: post
title: "Linux 标准输入输出与重定向"
date: 2026-12-07
tags: linux
---

Shell 里每个命令默认打开三个文件描述符（fd），编号 0、1、2。

## 三个描述符

| 编号 | 名称 | 默认位置 | 说明 |
| --- | --- | --- | --- |
| 0 | STDIN | 键盘 | 程序读输入的地方 |
| 1 | STDOUT | 终端 | 正常输出 |
| 2 | STDERR | 终端 | 错误信息 |

`>`、`>>`、`<` 默认只作用于 1 和 0，所以要操作错误输出必须显式写 `2>`。

```bash
ls > out.txt        # 等价于 ls 1> out.txt
ls 2> err.txt       # 只把错误写进文件
```

## 常用写法

覆盖写与追加：

```bash
cmd > file.log      # stdout 覆盖写入
cmd >> file.log     # stdout 追加
cmd 2> file.log     # stderr 覆盖写入
cmd 2>> file.log    # stderr 追加
```

两个输出写进同一个文件（推荐顺序）：

```bash
cmd > file.log 2>&1
```

`2>&1` 的意思是「让 fd 2 指向 fd 1 当前指向的目标」，不是「让 2 等于 1 这个编号」。所以顺序很关键：

```bash
cmd > file.log 2>&1   # 正确：都进 file.log
cmd 2>&1 > file.log   # 错误：stderr 仍打到终端，只有 stdout 进文件
```

第二条之所以错，是因为 `2>&1` 先执行，此时 1 还指向终端，2 就复制了终端；之后 1 才改为文件。

丢掉输出：

```bash
cmd 2> /dev/null            # 丢弃错误
cmd > /dev/null 2>&1        # 全部丢弃
cmd 2>&1 | grep error       # 错误一起交给管道
```

管道只接 stdout，所以 `cmd | grep xxx` 看不到报错信息，需要 `2>&1`。

输入重定向：

```bash
cmd < input.txt             # 从文件读
cmd <<< "text"              # 从字符串读
cmd < /dev/null             # 立即遇到 EOF
```

关闭描述符：

```bash
cmd 2>&-                    # 关闭 stderr
```

## 实际例子

后台运行并合并日志：

```bash
nohup ./app > app.log 2>&1 &
```

`-s` 静默时确认错误也一起丢掉：

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com 2>&1
```

在脚本里把整段输出重定向：

```bash
{
  echo start
  ./job.sh
} > job.log 2>&1
```

`exec` 让整个脚本后续输出都改道：

```bash
exec >> /tmp/script.log 2>&1
```

## 小结

- `1>` 可简写 `>`，`2>` 不能省。
- `2>&1` 必须放在 `> file` 之后。
- `&>` 和 `> file 2>&1` 等价，但前者不是 POSIX，写脚本时用后者更稳。
