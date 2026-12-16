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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T4QTOVXG%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T104534Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDKV8dFYp2bwMLMILKiDfEhUvalcY0DpfmxqOqJLZKTuAiEA0KmWafyk0gaCyVUeKOeTk597lFq5d7joLlYFQ7o8XJQqiAQImf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCi4kDMw3UZKSHBkSyrcA%2B8G3BtBUEc%2FS0dUozW8GjVVuIeznHt6FB%2F%2F7c1CXqy0ZiUU%2F9%2BnrGE0IM%2F%2BWvxD54gTWigJq7esQBbdHJ00j5I37iIMxdzzwFB%2BJf4%2FksgeFPEZFQ%2B9uk4zIcATu0yUOsQsUiOTwxMfAOa3s0eExPTefPO2rOTiXHhtX0RRGqbj4nCWwBR2hqb%2FPQuerx61%2Fvsa%2Fo99uBu88podD5J1SdR%2Bpkga2pNO%2FNPvCMpQyaXtdXYAJowyZa3XpYHbzhGv2b%2BvH5hmQBPQnrjYpNYiUa1%2FrILZqKT9bI6Bk%2B%2B%2FGnIKMtfiyphVU3tXAH%2BZD3nRg4uqnL3oYEWXOkNHdJjh5COU%2FVWFJvMpojcMI2WgmIe8NYLxX2ZvGq396g62M%2B%2BQqm%2F14GsjmMMnlSAsq%2FtZMLorT%2FMYC%2FdI61fGFm4RKsbAqYdGWir7FKwRk32QlpUtKPa6ab0rU%2B70vytqX%2BEfslgPXW5FpTEhsKO3qUqP3eTQjEO1K7I6WyM1tJftxtjisCWnHbiXJybhy25aSTmb0enT3zcLc2zfOj8pFohc3tOUT3XmdcOFM%2BUYjumEWr4tY%2BPWL6dUdD7oDX1QbXgwAffjWSXI%2FXqMS%2BlPeuEPfjXQJSWPC44TLGAyJlkMMMSbidkGOqUBgJzEpV4qZqU7IEQmpmNLuGWoCCtiG0gL6XTZh5SShC46LMgxI%2BvbHaQ%2Bsph84Vtl2hcjej5XKeCJOKaGtLPnIdbCLbhuITCl4510ZH3rZU0G1DpwO6lM6NEiiD95naOJn%2F6Eq3DgQURLURMoxKLz68%2FlwnuKmhMqIEZtBCOKa0BQDPmQgQp9aIgo3bHNO5jmkj8%2BNdo1HKppYG1IEhlJJNblqGXx&X-Amz-Signature=5611232214545b110eace9799b4a81ad612d0914868c40d5ccf0c8611eaef033&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=85014c8b2a76f387&x-notion-source=api)

