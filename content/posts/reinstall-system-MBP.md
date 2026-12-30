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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VJBDDYZR%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T043053Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBgaCXVzLXdlc3QtMiJGMEQCIB7byJJgmfz%2BR76JYQBG0f0x2wT4d68U%2B%2FNE72pEwEayAiBV%2FvLYmbY2KmbgOqJUq1grlnAi4pLOFAx4%2BjzvjPM1ECqXBAjg%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMz2Rz2K2pDzM2%2FJw%2BKusDCFERS4%2Behy8ASIBqXrNKveAoywtkUYPcllbu11nXWVmt%2FjmjyZ%2BDRhql%2BmRwQPgqBogTpxJoyNkdiebUiUlU%2FhhSlqBZBN%2Fm3RaHy3%2F5nzzBfxuAXRaSCxbhuT8wXfk4YNj%2FnlIeIaIm8ELW41SJt8mpJPjiBJ4VDGslTBP2Aos7SoAtj%2FL4M0SI2ReUjRPm1tHYAV6hE5RC6yHNNZqVSr3%2BCGp4yXsFD%2B%2F%2FAnbwPahcIA%2Fs9Ql9ld9%2FgG6Q5BSGlBu395D5zrM0rol7ui6QUKTTCgOWBhgX9a4bjvQfE%2FQ2yy7l7tOecYz5f%2FL3bygbyUCjshd1SFvTafQsHwL7fDCULUV%2BKYc98WMWqMAoeHVC3xbShu0neBQ52HqaJGyZWZT5bdAGIyk05xm5FAwA5oSNW8KcYGquQkJiHrSXOkjqZ%2F5zKlOW2A2GDiblbE%2FVQFtj26zXv0y1wzWJ8w1JvCYUV%2BY9mou4cpWUdYYF7yvqvoT5lyW%2Bs8X3r2%2Bpkgjy5kFQEXTqAArDZi47pIFQRmEZSEjeaWUZAhAnrStuHvFutBpHbDS%2FDl23RYSvyV6gCOgL73Xgt0yCfv%2Bsy6cRrHfuN%2F3xzuCIx4e%2FEY5Tl1CteIL05mmnwGJAC8Uvm11OTopHsTTEF3%2BEmhgw54jR2QY6lwEg9NQ1IvfpGTbPfuk8nMe%2FbUHGjwNGUMD0boTvr%2FwqxzdbntdPImTCBt%2FfgokK3XeE11B%2BOc2b9%2B5aFiKFlrdwbUxhNX%2BYuLEyNsukB5yFw2k5NzwuAfC7nYA54BnboBNhKJIqzPKIb7KaNhMTaREY7bdFjyHxjemiHpJo78%2FK4eKjwMk3n%2Bc4F4huL1k0dzs%2FevmUcbRF&X-Amz-Signature=87308f64d29bb98bda550d8eede44cd646767a0166718efe2ae3415c39406786&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fb907256eeb0aeb4&x-notion-source=api)

