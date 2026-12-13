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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y7WTR6GT%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T110719Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAj0J%2FeBzSSF8hDKoWaOD2Ye4ELGkDl8qL3%2Fct3FiGp7AiEA%2BPDxBuf9dl4E5WbhuoJW9PSOCZtO1oIEuAnpbQtOnnEq%2FwMIUBAAGgw2Mzc0MjMxODM4MDUiDNKmTMwMi4LaF1YVNircA5EaHGIxBGmRT5JfIDA%2FH7qCxQ1yOVjcqri4aMVc3LMz9onGvUiezQ1Qn%2BoF3zK85QNmlqDYXpXq3pJizq%2FdOtZ%2FxlwJLJ0mHMRYh5Zl1j6y5GOP8hDes1iY5E9PIMKyBs7x6eKHWSJRKZNd3U%2BBlhCgLIYQc%2B5qwiGY0fQH4PGc9rFsI9PM92JVQXYxgck%2B0gmGjxWmVM%2BuVyrN2VEdNtXRQSCpFydNK1PUJ3FtpHums%2FjB9ATywZp4MaOMeMeRSAs%2B1q%2B%2F9eXpwxLz79jnyh1KRUYEwKAp3uEJQC1Zsvp169ET2DunXbk9wlB2t%2FpAtTZEfLLKRswiy9dKmyAMEzGJenIwt6fObXqnJ2NgnYVAaZOiMs5YeaYoH0D8KfXxTIQTh6ILYZcoPT5Zm9Ba2T7dBtkVI4OmbtGf2ZHKXCPlNANhUl7UTMKyLZAH%2FOfdwq84HvorSwlSHyxNdlmCKnjLWWms2KCV4Xsd%2B%2FKQa%2BN5eT1e3KErlYIO34JS%2BVcx%2Blzjl0AFa9XUcEnJMyOfShK4itKxVPB8ZDOzxAuhEr9OE40xLyDZzLVGop9Gw5sEdyimdEtbLPpkhuqI3RBxa8S6rhIZ%2Fxx7KP2Az1MnxQupO0eIu8vs1awx0n7qMKOc%2BdgGOqUBwQhJSpBgyI882t75gS3qvaWSfr6CyE4TcqBrZ4Qh7cQB4T0Zdmr0XaUzVIiUx4YXoRMmXQS%2FMqUaS5ft1bzzdur33S7cwl46ayRcF4QHx7mwOBG3pGsRlFRDjew3rOtnyIONj1lTFaZdaOEJB3IXaQR7%2BstM7u1mhUOVFzRELy2mfBe52dqLavojuol8yhmBe0gseM7Qywd59XaSag1wmriX1LVO&X-Amz-Signature=7f26fa2e5d78816deb0517f69608041222a01c2095b2a2268fffb84c948c236d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=71a9e68129eb7a6f&x-notion-source=api)

