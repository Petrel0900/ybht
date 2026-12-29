+++
title = "15年老MacBook Pro曲折重装系统记"
date = "2025-05-17"
draft = false
tags = []
categories = [""]
slug = "reinstall-system-MBP"
+++


之前升级过一次系统，一直以为是大苏尔，忽然发现其实是Monterey，难怪开个浏览器风扇就哗哗响，于是一秒决定：重回Catalina！


[macOS 重装系统](https://zhuanlan.zhihu.com/p/39103887)  参考此帖制作了启动盘，十分顺利。


第一次重装，出现“应用副本已损坏”问题，根据此帖[macOS安装过程中“应用副本已损坏”的解决方案](https://zhuanlan.zhihu.com/p/91707695) ，修改时间后出现“验证安装器数据时发生错误，下载项已损坏或不完整”，断网、修改时间、重置pram和Nvram后执行上述操作均无效，遂使用下下策——联网重装回最新系统，然后重新制作启动盘。换了个U盘制作启动盘，成功重装系统。


结论：前一个U盘有问题。


于是我决定修复这个U盘。


参考帖子：


[MacOS在Recovery格式化硬盘时出现未能卸载硬盘 （-69888）等问题](https://zhuanlan.zhihu.com/p/346322578)


用终端抹掉，失败。


在磁盘工具里抹掉成APFS格式，不成功，提示-69888错误，有 (fseventsd）进程未结束，但抹成Mac日志式格式没有问题。


于是准备去活动监视器里关闭该进程，但是关不掉。不信邪反复尝试N次，无果。


于是又返回磁盘工具，打开，删掉下方盘，再次抹掉，成功。


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665AMCWE46%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T053137Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIBeNzBBaxsYAtVuLIgzabkXIXJMmdu4shee1KTy0rRowAiEAhP3SqxSEkGP2T7FnnZIrlyi%2FEoPqshAuU9QFQUcn22kqlwQIyP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGiE%2BOJHmIL8Ssna7yrrA7%2FJNpuC3D6%2BvC4E5iBY0NrHUJDKMImAnMXzgQP4JX23ujU94XqoHAKiZY6fBClFj7hytRePRfElPV78yWisalGSK5aU3SwD9I3dD%2BUyBYdYZNfyRfp7p8DINi27ORgL0PKGRqBH3euZVZO9H9%2BBjogXr%2FS%2BllzjIN4sQ9eznFpk7FYz0soMxy4QP73qsYX9Up%2FUMznhK6XL2b7hHbeTX0aN201lc0%2BM%2BX8bKne3v8IQ68wGBazfqTjqhBVG05RM35uDjEM6tZ29rhUl3%2FhQa6%2FYpNzuZ1XHZsjnHmgqgC%2FfKQvm5PXraF44NiKnMKtVxKdxnaRZgVkiiHUDVnET%2BNv2%2BMtWoGnKSY2wvjvPnVTM5S6Var4%2BfO%2B1HO860K%2F0r7wlLyII%2BriSPjF%2FJ4zW6LmkkHKLhqmQhono0sZU4tbM1NJ0hr9hE63xbIdq8UO0tMu3YwF%2FZkm8JFxpIDUzvjvMhDz7dvtuPVJKqBxbnpNXorfKeAVWsO3m3aOXzHK61t1d3oTWPil5faXwK6hTosPI4yNnPRXxZgNE3AladK93qxHShzLcphogCBLKthaMIIC9lmZIM3xyzhdGPdp5yN4%2BtLhK34BXn5edAKJUnTndl2iuwzGQPKFlQqZc4W4CurLkXZmpCeDqe8p3MOLpy9kGOpYBpubJHAvWxzCgRmBm5keQptyEBvkUlihh6epy8LOj8X%2B3GdmifRBTZ7HqfqJ%2FwXl7ruCelKkyo7STpY5s8EoIanTgjgPkiBmM0UN4kmFiCXGpuOTM0u0XbqpNCXkonD%2BllggYqS%2FLItabL15oxstAsaOJiBQxshIYZdReFzj1VSBYK2uKOE399uaHPkULzcTwxmlZq4cy&X-Amz-Signature=bd2a12c1de5e6ecec43059c008771139f0e7b8138ab68ef2cb9305d126a738ec&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d1405ece7af5541e&x-notion-source=api)

