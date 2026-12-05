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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R6VY26LE%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T053446Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBtKbw5xFCfjb0Z3f%2FO0or3yYyCjKk%2Fi7mNa57D%2BhJuDAiA5HxNOUNyb%2Bbui3TOzgPa7Q9N6inke7GsfcpH8E0xKsCqIBAiO%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMYUzHkDCgU147FsfFKtwDToyAdaWbqgrXlaF5LacYvZRRMRAvq63t2TYp%2Bh9mSEYhl1ctHrvr4WTOXE6hG36OAhuUY29I4P8KC%2BnYP3p9Ke6%2FXupIlfCg2ICq22upGuV7%2F5Ms7f5yuNmzJXeBnCq4bOzxXPz0iM1PgjMb4nP67odQ6eGBnqhhdYRsdvK0nqJqgeaHlbN2q696RnRpOULe0pY1gPIIHbSoRzszkY60h94OgkBT%2BWHok%2BPHgiU60ABiveBNpitmNCcXZaib4dIs7eNygo%2BVYrO5jnXFSimTMaFuq5vQlgNMTJ7yITQxjfTerM9ltwnv%2Fq7slhG9%2F%2BaaPaPpODPfAlejdP4AYBFxh3VLXcweBvjdgQaXVGfxVIvfM1ncPaVGTGRvVlzMwAn5dSMbqn3oX40rCDTDrA%2F0AJQ61VIyrvGIajHtYtZwOpqYlGomXMgguRNzDkEvX2UTdAj%2Frg%2FpGSf0y7lTibQeGLqOSPkOSpb92C5xeyuzxDn%2BToLZESmYrrs03jmlPzc45dleLuBu5d7pjdduNW51HJArzZs5nLZcKhFrVnWiUp4yg%2FsG0QYcKwvgUme%2BIJcHX0lEDR2JureEA1TNlCvW%2FqxZe4rpOtkWsrmc3gWUqj6%2B9pgNRy1S0Pmhwjowra3O2AY6pgGKRG6YfakMQkqV1e5zwOLVPtkmqgRHIuHm%2BvKnZXuXkm5aBidh1IJ%2FZDkjs3ewENdKGKkmBS1AsZ3cMOm9bFaOAwMnwHFmVhaFF15bmbSbqDtsLhaSNzP14yGw9Qkb%2B1rwSEdWasAbN7wd8mL2vMTixy5M9SsFY56s%2BnsBWCYMeIQ54YYuXFrw8bvPmLRwyO2bQGaThg415tDyrNcVH8utqIJyeCVd&X-Amz-Signature=b80f3cc48e740cecb967c1be223f27e792086a09258a79c5c052bf2507d41933&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

