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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S3E6MCE6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T133312Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG4aCXVzLXdlc3QtMiJHMEUCIQCv33mN6TlMwXf43PGZrIWG9vqhkcECwuzEXLAP8m722wIgHCf2IJosER9wnTuIykQqWB8FdQ1GW%2BF2M0dgqgI%2F1SUq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDJ%2B47onrBNZCw%2BfGkircA%2BpfEW1f9sKsUsvqdXwgyq58A7dQScGixrbng9iPzzkCPAePEZBO%2BmBygc%2F3rz4hkiEoDQ1yI3a3G1iGVARFYaCvDEGta2D2nL0WjBg6%2FB4N0HfFzKaDRhZLyak8ojZtaG1f2ZA1fYC9Zu%2BOBdRtRUf65jGGkIe7hNEIJiFti1ND8xbc27voVClR1kELXN4a5OCQOH3oC0Rx%2Fb%2F%2FcC2MFVV1o4mx6CDFXR9Njf9uYgWaQsM4bKkzFEHq7BAaGX3%2Byx6YvVsx0x3hW%2FlkPGGuxrajFy4tNKn2GI5yY83412ZE2aVmT8y6XWF8mVwZlsDPOLm6TErG1aOi4bnupnTIuvhvRxSruQopRXGO8uK0EcGxM0VQcrmHNtp2xk0dH%2Bn16lt7JQRztbFlBHdSVE4FA9ZqLveK0%2B4IQrJjS7n911ACH4ICk%2B5KbwWVGR6gNXwAoCiYpQIpFqfBi9%2FS7nzCI3TLbP5%2FnMaxAlO0xFw2A%2B5qb6gyIpulwNw5j%2Fw1KBk9WNEBjOM6Ez%2FWoIS916%2FVYpTeFmRTzgZHCG%2BNrRlzoE3I2P%2BbWVfjFsQpuWQYrVAGinO%2FRq6D5Jh9H1xEnTYMTxU27fQSUs%2FvB1FAszJ7Gt8MMbnRWE6IYKnMTCb%2FMLqUu9gGOqUBrPPBZ0%2FHn9Ge%2FHrCTkK5%2F3iSywKchpdiItUUqVvoOvg%2BPhJLnRucZIIGWkHEp0aUzNLdASonrzqEHbzrZ6OnStVbjBM7HRJpFRK4bgdpJtkwOOiE%2Bo8tgXsdlsQ5deqNUelOJ14Vi6IoNZUL8tdl3DNEO15tvixu34bbeNxTBvwtyXuKyC1ncvKD6V5Wjnb3BpU8rUvbToigsyTBGM%2Bou%2FK%2BfuH%2F&X-Amz-Signature=3a66a317ffeb371b76964083c004f18ea648a25f28a50964ae55e061841870ce&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

