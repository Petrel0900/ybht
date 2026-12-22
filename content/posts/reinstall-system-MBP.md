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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664X5V7QPS%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T050429Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJHMEUCIQC2h0sSChos1ge%2BrkcN%2BYWgJYTVNwgCUtgvvgB9mKEDeAIgduV0Ti0eXzhw1LZW6oUMeryni23CVilcamTSYI66mngqjgQIJRAAGgw2Mzc0MjMxODM4MDUiDMk7dwFbGiXzQAYy4irrAwcblzuFa6p5zegIw5GdO2wtQtk5SeJiZDxKVH6Ga%2FIaU50nBgQNF%2B2swdFmSEPB2sAwS9k%2Fr5kTMROyKLbKhRl9YyDSPC60Jo4%2Fb34zCyfLm%2FCHChy59CqJLrZLU0d4WRTgDxoOnPhq3hV8LBYthELCIHRLjYlM99dQgcP12QrwMDfA%2FM39KL9qi7NVrONosAw0%2F1chyyzC75YniuFHG7wzmSKEomRmBAv9amvpI0zGL3cwf69eyc10B%2BlhmvU4M5%2BE7Nj5TDmetwnbgJZuCgtP8MbPkTy4aNyBuA%2BlQtESS3vFmB6V7RkfPnwPcXFiICNW0AR0eJUTk7zWXscLxcCh8AWrrnNERk9VL0kteOzKigCrJyETtuh6fx1TzMkbjm0u0SxjLulor2ODVsCIIU8%2B7xNW302z0EhuNNM376hU8kM3vFZmmKuzYm57QPMpMvtEtggPechAAyKmAiN8kwFTtHrZ%2B5In36N90RodhLthHgNR87AW99A0f2%2FCqiUmP8U1gDmgo2nSMmSwsO9wJx6uEgHvHACgfqMbXK7kXE1KrMScht3vNFMVD6zEBpZAVhmofUZZETp4nPB%2Fov6QJOEHvYsBpA%2FdeiLDNDkdIEowD%2BkgCjL0VT8frIvjUDlbLkQQKf2ugTRyabV1MODmp9kGOpYBcvdJcsWPqHLyHVCzcZhlS4bc2ZS6lUOjMcyEjsxadoUJsdZc4QgDr6ZLuwc%2FjMnFn7cd%2FAG7%2Bvwn2p82TJWOyJbdNjp9FHn8%2F%2BStaTneXFuxG7ElP5FrPBV1exvySCTFkfEIQLg04nqVTiJe0eIkQEXuO79nQXyCoSgKpNTOdMxnP2SPRRVsj7pWKbMxrLmndQJ3Z3o%2F&X-Amz-Signature=38f5a2e096bce70ece150e3a0dc7da9d44633e92be28788ea47096fe6e645df3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bf178994814a6809&x-notion-source=api)

