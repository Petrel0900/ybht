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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VVXB3FOQ%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T085744Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIGQMBKXmX4yx78IXY98bXXl52R6npcypMPYB%2B7QBwgXIAiEAhsSJ8fSlr%2FWNxK0ugFamxxH3%2FzxgarTmzkhrhRLO0DYqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHptxlpkDxHxjB8PiyrcAzF6vLpgatiN3rB1r2plrWvQvVZqoZWDWqfeVkiyq864%2B%2Fj4aiS9oypFxRRtRFI51KURQQ%2Fxv9RD%2BWW2jNv%2Bxc0%2FaBanOiSqFmstW1G2YLeS%2F7sbDn1jjm8ua7Q9iBs5z2Kxw3xOlCWGyropaTjl2VtNwFeRoW6%2FattkRrp4u7SC0xAPzLLUv0Ir83xOFW%2FqdkzVfEKsBjYX0w6YnJM7CKpA7H7ufhrnNMDrdU3uF1e6OPK%2BJxVAYLhmCjglGmQrD1igPxtMmFv0d%2FxR%2FOvp8ie9wzBBoIUKDtSca1BL4mkbwWptUuxeGpr28eoGvj4BdSZFHkdTRSBmMU0hkyPEuPXNL4xAfJWP9pIrMygH%2BcwSYHNVhuBY6%2BGxGwhUY6AX9UZk39b9Na%2FVaGPx56sxV5jaB7iUtUuOgleGGixsoBnPO2LtEMV5sK1Y3HOK2aDqIsu068ktWsBUa%2BSWwEXnopsCH8KKUGnAh7rsOzxAvRn5oN82UVlUQ0GVt2soGxw176Th3LogGqKQHpJ6JYhhAX7OA%2B0CQ0DDCvrrHC1VVOqBojePw%2B%2B3yz%2BNBVOhtqUAo7Q9%2F3gIi5cW83B%2FRNQbZmAJ%2BMbK0nm4U0YQw82spOkXjKXCDGHsKGHUMGRvMNqc5NgGOqUBlSrwtOlrFFhCHpRLWZcCKPTj5%2FZGQxpPT7daBRDLOYvgCwK%2BT%2B8DsGWm1dTAQctOurxGmzSP70dfpVWuiTLtCVUdgF%2BYoorz3mWIRKFdNPj4lAa7YVN3E3olxAwysnca4KNFw2meKWX9yuGEx9EzyJfbNWY3O27MIFa%2BFfmppgENxISzIE6Bb4JIx3cJluQWIdzDO1VCmq3ZKeGk2SLsLVGrJG9S&X-Amz-Signature=f4731cb3eae633ef4c72870c03085498c2493e9d37e53de0cc96bb1034a8d174&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

