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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UTSDJK5V%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T045746Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDEaCXVzLXdlc3QtMiJHMEUCIHp%2BwpYRzYj7EKG%2BIMbDJTlVrMEVGtgGQzPJL%2BkhEsVBAiEA5rK7rpPjVqZWAefJ%2FFsIUM86XVQ403GzW%2BvQ0sfmrS4qiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNEWHE1naDLcDxPokircA5o3D98DABAlJduDZO5oHv69yG3eFKo145qk3Z1XPfx%2FxjKyFwgxicErMcvLfwr7JPXSViIS09PvUmDDMzO5d0PMOQcp0JCDZzur15nTCAuwh0L9ouuGVojVuKOGc0NOyjyM04K8HAB50YGEKzzROjaE6OmLsfIixfy6qPmJx%2F8PFzwUdWQRsQo7xCHpA2SiGs6Tcdd8gnaC9Sd8T9G%2BfUaNf6b%2FEZhB2qJHk%2FwkcL5CzmXiXBwEBT8TybtlVmS1JWHwhUs2fJyJw5OKCUqGwSvovuygfSKp9wb0Z80kJDs5gx%2BD03KXdnR%2BgGXWWPHDuzfxX7xzbtPyXhYjYCUE%2FYhfqOQs086xGSejcB9UXW8Zc2MRfFXhwI26L6h41MsCnrA4WQu8TXRxgDJoSIClfKo6kaQBhrU%2BajyYSmhg543NVzMr%2BZtTV0t1LU6HN8p2yrZnKNP1UMV9Lw9DOSbxOL83zN4JPk8WHvxekpeWm8LrvxUs2PjY8IwqKtbg2eenklz%2FqFPOAGInsrn87MRUpw9jKIMaywi4ApdIOxUi%2FduKpC1qNmfdKqv%2BdJGTrnjDxXxXdq7EzOdpPDZeMmY7APgKSNfmJr%2FHB3BZJ16xSuy5WAhDZFEGJop8OaxLMLnlrdgGOqUBAI6%2Bp37K%2BKXukvUib8QOx7YNKDnx%2FsPNR4%2FfNUH0Pd2o7pCLI7lZSYDf6q5AMJR1fa1domjSfty3wR4GBtw1lgeMS2UR3BRArciwB%2F6RmSGqUG6o%2B7J5nniH7aK%2BfjfyG2XP845rlHpFBo1mzEn7pTDIEmS7hTIeuM%2FM9N7PogLNocQvBS6p%2B3GTGIjvhk8X7y4ye7hFfELmgyYwK1g11CKl7CHF&X-Amz-Signature=d454a52df3f8b289bad3a6115ea699bda4953952bd7cbddf1f0eaf58da47ee62&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

