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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664LERIO27%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T041205Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEtjTZkczVpieZ951bqWYMy3Nd78z5jOAo5Vaf5CxxbaAiEAxZA9OsWShoo7tUO3t7rXt4NLvnn%2Bcjgh7XCJI9lGLyYqiAQIrf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCSehq0l508HPnEmUyrcA56%2FUBPPyU2NsL%2BWcZxr4JNGEBkBJNMjH%2FmCQNuHkbs%2B79jSq%2FH0MzwWNDIsUXMgEd3Nk7klxyaCwGP1KlalnerzPOxZjXRupTcdUN5vXR7C3I2w%2FFTO3qCmGFmUiFurVoZpcU10hWOKuxQyuUP5vXS7%2FXLEMqCnuV%2BQJxkNSydcv7J%2F9%2BwWsXJC6mh330Aj9%2FTbk7AEMerUD8S9x3vBzE6WUV6%2BCkdt9M0Mdk7eXHJDpcivoyhYx3tD914PvfDUJfKFAxZNT%2BEXzDzK1ItPYpiRaAVzIspW%2F%2FlUzlztMkVvKHb3sWlDkI7ojhH9a56zNXl%2Fk3a8PicFv9oLkuSq1Uji8p2gezF63Z67otElgY6jtYbZcEINDrKM%2BCMNFPdlntfyxdR6PryDaf0zo3IwEfUUWCXcWNly5QGYawNXLj%2FKRHKw%2BmytWT9iym147vR%2BkDZx6xmgxW1YN70KRSJ1STLYR3kLE8ZGHJkGGMplDBtvyCm%2FFbY2epkVCgHJpR6orQCSAxom3tWQ%2BsvRilJTzzlAcB7w%2F0W%2BcB4x4XmRWzvsOAtefxAFvGPYRUjTiIzlwTIM3yWrIIVb8QbKEjtZqTJC3jqx9mzU%2Fa7Busa4w6MqXyfkC71VMbBA22OPMP62jdkGOqUB7U6ri1VpHc%2BBY7Gn%2BQWhuUTOj8mIhyAY5bxANoOpgfVcn8lm3%2F%2BtoXZeuoqS43Qr3F28vPgLvvFSOp6d7ZfxQGJFAfMwwJ7gAVOdmU3DEBaOJpdKrtqxbI%2FyReT0REyRqXDkxbHepwPQz%2BlZ3ItyFCrqnoOMP0MyU6Xrqy3vNa2bWdrLIW0t85f4kmqh4Qb6TTlIZaix6mRzfdRJqJRMGehVkYoo&X-Amz-Signature=5eab844852d231512cd141a62ed94e96fbbfbf5e00ad8d453e8a7544ed313207&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0d2d1617e3c26909&x-notion-source=api)

