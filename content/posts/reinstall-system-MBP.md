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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SL7YDJ24%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T051423Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCD4NVAr3JxTyeiC%2BDJ%2FSK2K6PUaxvRvsoO%2Fe70WXn8IgIgFOlzfVO%2BNxKdxjZE5VrY4FYVSNjYoowqJYFqzHuQ30UqiAQIoP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHwkuh5l7PzftdGf3ircAxUWFlxIH5pbSgdvwZR6LPI3af6nr3WSk5q3uYHqvIWLaP2pwMcSE7ZpS2U5%2BfUqBE%2B6G1VsNXUbTlgTBaindcTDfe2ocFW%2BvOfO2SU6pTUhTedeMlYb5lIry8Ix5EgHgo65pUnj34SlZ1LFqv7l8DM%2F89UcEEp4%2FR5szc1ficDK6119wb%2Fv%2BOC9fZlV7zv5GQ0C3ISW2dxDHk2U2OW80O0m3%2F4MautlJZk81mvDNOsnFJS60NixLaBzPKJpYsNgSJTxqfjt5vTLnXYDpZUQ7UOVk4gJRnkyKtqwWWGJEADj%2Bp3ctmRKFFJv%2FHZ3LuMuQjQDIHLisFBDcto8INvInF5RmgHjDF3iEMXjZlFtSOQTpKKZvh45%2Bph2g08yxNLQP0G7aU6R9e%2BUS4Vps9AtvuLs8SXfSMkhcVrnks30XJD9ngVpe1tciWPk6V2l1vJaE8h8MEJKWvGK4%2B74uGJA3xb4QMcvy3AdnsvVaLOuu9s7%2BEJWApABacVuyikoEcxoLodUEPpqUvU8aTktp8KUPCFGQ%2BX7JovlMqj5FJPWVVUljaTqLEmgnHqiFwQWjQ9GcmI7IJYRBSa5ERuJpt4zXQr8t7GGBH6IsCT%2B9T0oyVG8qSC8L%2B54zrtqVBBDMIm%2F0tgGOqUBVOF5PO8%2FTmr520dAAPMwu9kIzu60CC0v8rEEwfKI5ZIBOCNTYpAxJjEo%2BuGbfPsUntyxitSgrzC8K3E%2Bk4oNkefoW%2B2UC18YV9Ya8tPR7q10MCkCkV1MBKRJa29JcCyTnSvdwmot3LpNzKESeETViF5bmUwhZ9YW3WKOXwjgJwnRSe16%2FKJp7l6kSWHQbGKZb6m0nzT4vNGoBh7oiBO3WIB1X9yV&X-Amz-Signature=fad4b5cdc81bdd12e32a4a0483ccaf4f3551333d6282ac7ff5f9786fa055acbb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

