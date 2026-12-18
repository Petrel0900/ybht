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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XIK5KONM%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T033229Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2NpJtF%2FOhSIo%2FRKnLnhyIsweyYTDgXratuaP4KntmKQIgY4zoPWXnzooqO0ELT4N8wjAfnn%2FRP9nMGr7qgnCNz%2FAqiAQIxP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGDHtP5PgXSC2uYTCircAzkVBJaT9Vigk4fSy4OC%2F5IXJOiwrD%2BCmTOrYHo%2F%2FwHg9Vs6%2B%2Bvula2qYhq8%2FNKb8g8pKfrpCN8JKCvRWSZ5fxYn0%2BQQv69AM4Bj58UQI%2FEuU0tXU1mqewbjycEhyEGUVrHyZIRnME2EitmU%2FBjUkhVpUwtcWNf54R9hsRJL3X7V6UO6EacCug7I9cN1OUH2Mq5YERMdPWUiLBDFu4L6XmyFnsw79CjuVqT%2F9rnisZVTIYG1H%2BS8xgjwydGK6rAg3mrl9mm8YMbL8h3UVDlqYihMObjAGmrIkej1gUrOUcd%2BxAQWfrKnkAAmmhn6pDBRVDnPCsdUlUzlO2PkrH%2BMZiirDtNxM0r%2FpmiiWTQUXGYTb2DtbZeNPaXfPSsiDTc5HoK1G89gD4SG5ROMHWXMAcm%2BvuEthTlver2xX7AfUaP%2BkXuA8%2FWujDhZmZYH%2FbzSJZPCeHWO9QTgGx8w0zGlmC%2F04694Jo4nckCK17J0RPrCQVAZs9hB6WBRjqmjmZGKBIl%2Fl74eFUvxmLLiykCpFYROtqoi32tN3h5DkDczZcjxvLEwtcucmxuxEOFmdWp92jgmTPtYgLtL%2F0UheDuU8U%2BV3m22B%2B2nZYFsnNDO7Ez%2F518Yjr4CSjhJjaHsMLzOktkGOqUB%2Bf90Y%2BNSMq6DV%2BrSc2gLqSKOopCdyGOhqEcTEKsISwqwQf2mOevqJs3xzxuvOWBsG%2FryQiS6kliiE4oSXJjG7vNR8Oe8xBe2XWHhEXWzHlHd%2FwfJy8GxjFZSVhcH5USkDUJ1bRKrLAee5siBtxqZeV%2FctK4l3uyceTF9%2BbNpdntvKZz8PSD7%2Fy8UMps%2Bzvuu3kE%2FfHe36RE9QNFzD2XSlHQqzp8q&X-Amz-Signature=3cc8e2eb2a2c05ed98b9b6402e5fbe109c51b69eae716d016a07a1b27323d50c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c576e13651e85398&x-notion-source=api)

