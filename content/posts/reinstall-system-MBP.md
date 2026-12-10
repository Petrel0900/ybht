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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665UVSBNLJ%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T122606Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIQCfVuGMj8VlcKOhJjB0TlqF7fP2LpETo9r2NSCddSrcJQIgNX08vIQhlVgvdsWWaNzVu53v6CwW3z2nI%2F9VTd%2BRIdwq%2FwMIDRAAGgw2Mzc0MjMxODM4MDUiDLWHWU6FOZ8D2QAOsyrcA6GrTZ90tQHypjWhVkS7Ngmmr8ZLVc5UoAij2QjQmbzDWQe0LaagIgnIuIan4PbMDoDmu7%2B7ZWEaC1KwvXlVvdi2PUUj6R3YUdSQOo0hYXTTfqd5SUkQnORa5r1D2LIprk8VzZ6zaBtd226%2FqK01YdsC4K8eehnp6A6zSIUi4CIZBBnyEQmYPeO7%2Bjag2d%2BWZxc9urbjZDAhnfv9CSt%2BYW0Rnpkpp4TUv%2BFTP6hX1eAoFPSbmt8xai6tglHNPR%2B%2BHDT%2B%2BPxV3j8KtDnQ5%2FREh0yhN1UhwUdptVaih7XBJ37mDSttowaZDW07feg6BthZv9JBJQPZxITdRXx2H5F8wYqIVCXJhJRB41BTgnd8Lix%2F05fwQEDWss30F%2B5CyxwqoM0YyK4kYVhxh%2FqIOvp98WZwGBBL9GCdGVZzfP6fuOrqE3wtT9mB4X4UVX6yRgrPZwBUpChLtztC0bgBJ7lBP2rcV990ZzmKHavsTCansoz%2BfbYPsn0p2pRVwI%2F%2BmDtih3zhYD3%2BN9ZGLvbftM9bX8VEky6qyWpItK2lboZW%2FBdNgm8rgHEEUxedvtZ1BjluLyRSvG3CRVqmfTLZDRkoXtEldB74Dx%2FXunEt%2BUgIlAzOequAn0XZvPu5DNLpMKWt6tgGOqUBX4%2B%2BJX659HYriaRo6TU5a5CcfF%2FQaCZV3A87SbzLWYHhi6ZQIhWkwiMAhtVRZ1hOa%2BjYE91gh0jUQRDzk1vJf6bsHxQ2Xy9cV%2BlvEiyXAQgjxY0epMMsEgsOsLMNmdVDY8cfOZFZbGobHUpt7vWqHtk3ckJenw22ZsLNPBUeX6fv5%2FUDAjcmbNKa825xJL1lQuF%2B1RiZ7S2UjPqwBPlcKdrF4BcG&X-Amz-Signature=878496c37b91443890bce9eeb0b75fdfc57505ed9d61802a7f7b6230c46db579&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

