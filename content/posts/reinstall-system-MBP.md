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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664MJXYVDF%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T053911Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC0PD8hzdfqU9IMz9o%2Bomx51jEPo%2BhNYGU7lj2XkUjcowIgPNql07%2BRHkJ9uhlfTnc5glbGZizMCro7BbbvV7AdClcqiAQIvP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDI0zzPynM7EEx3djWSrcAwVLil%2B3Ec2P5zugYzO5CvvYA04%2FKEer6%2FSQLCfDuKrxMhaLzFxw9g9XIoiZt7rc1xruUnjmvysfls%2FO7MonlRN9D94IGmkToSec6Vp5pUJt9vfDYDdLLRC1rmG1wOAWa8o8tXOvWAbIjq371RxnmiiaYY2TXYIHNW2suyKXqY%2FSTfn1AgGBOBDbEA7Gp2WX5vedE9QstbpEQ55BEQ78AakpFho9bE9eYEA7F6ZdBvYeY5Als82%2B7%2FBoZtFbsCSY2WpmpAODWWKdMt1j9lvAR1bPm4DOCqbZM%2BPMwQl%2BDTvsYt4q3V8iVS%2FJKk6KNB1XTjs2c2rKPJ6ZAJQ%2FjRMVUji%2FbZfIhEYe9zOu4NWCqnMWsv7jxWi5YMBTI7IL9RRqNzdF9pgkrYlQipsmJ5xlvuaJSnajMb13x1MpUNXtHtYFBmrQVUWPhl%2FpfSvFKGXg8B%2FKy%2FqnItOohGQd7eW14YXKaGZ1qre%2BpyrkLtQ18869oFTn4nuTkg%2BItqWM2mWS48%2FfBfNPoC7iA1XPYtViVH0usBxdIYKl%2FpDBhvAYSPds4n44VTxr104%2Fj3fVJX13JNKDt8ZdsjjBkTmgAtVSnsu0zH5KWqM7ebvmLk%2FoSa9Z6OjzbXptPztYUJcZMOy%2F2NgGOqUBm%2Bdhdmj%2FNC0EhsM5rHfEAIBeWBVaogxnhKCMniNwOCiZ%2BDieYskdjnzCcbE0%2B%2Ftfbc%2FBCxaRHzZBTiDXtYoWqh3Z6s7YiMsR%2BowiH2Xzyxpxg01jv%2FVLGiki1YpF5Bkw65sLr%2BNUL5Qq%2F064YS4uZRFceuiopE3Wfl3jG2zph0Qo5Fc8UFDvdWCxZrq99m%2ByUHSSGck5jnl29DF4rfnVXzMS%2FVKZ&X-Amz-Signature=2db1faa4c5d9ac8ec472068084040481d3af12e8bb620c14314f660dd605631c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

