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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VLRZZYOO%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T030837Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECoaCXVzLXdlc3QtMiJHMEUCIQCuE%2FROQl4GyI9gaShk2gBwj%2FrKtq4mQluNRWdYhF7S5QIgQQB1TX1pfHZqa%2FOxYE0yMBdLIkERo34y9riFLZLGG7kqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDGVzOy0fl7sDOLNdpirrA6ZDm4RoTO9SvMRZPUjd04pcs7kjPIZCI9rV3pRqzY9O%2BF%2BK%2BKZdXDj9KyFDg7SdmIEx8GfLl1P%2FBqB3etvum%2BKAUHbBWBXgBf4d5DbS%2BepFgRCb8eaBAIOcP4ew28UFJId6dHMMd6%2F5m6ulTp%2BEX9u0HwG6PYbJpxLFTYSTDrb7Kqw76mBFSqaJbnQzkTEx%2BX0FZ%2FsCgKtxS%2BLpI7jO71lKNPLJJ9QhOpUMsptZ4HQrhLUmBgQS1KGEybUx3Am6WiXaKue0Aly%2Bhs2gSnyvOisZEaboOcruSQ34VrdFVcrm0%2FnrHnGE6k9fnNyV1nyr9w9iSY%2BElO4C50y7wJI5AmtRhLvyhGGwrBLFQuFBObbtuwiu1TXCi7LX4YhyIdgTHcYd35EzLUAiEKOC3KPobnzEduIk2XFhhUbmHKuH4E13q6tVS%2BBmYdMQMWiizUlWCM1UBimkTxwDda4zUs%2Fo6lcBOkGJGR9VA59zr6gA8BB8bfKc4sFtIJg9nvMLN0%2Ft5dops196rAruysVauGB4KSXeIU0ZSkJf7K6UV5jmwKmN%2F57I01Inqbr4oS%2BbIf0cXlyPfFfef7Ov2w08FnUbhbI4yCRkP4okovl1TG%2Fk8xOFCsGfp9TPvFABTtMdjzu3h27q80LWbkg%2BNF6NMLfbnNkGOpYBx7W6DWkRBWmsbfkzx8lcRHNdI468BYYykUrnRhuQ0nccGQYTGSg%2BZIk%2FekWRgAAxpGhOQIdrNyGS1%2BDa2329E1NCXtn7aJawMapscQ7H%2FmsBTBXvtkH3CFXLSQYMzIvZmOkT8PjJIxhctqAP4ojAwSSkv5t8Bwm9wXxK3FfhYhzTsmQnQwnUZvVIZ%2BFM0Ew8gEZbNUiK&X-Amz-Signature=1c391d82a2911709a47511cb5169f2aca8cfa4e2d7f640663f20953bb6c00642&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=15c4e9ae905fc6dc&x-notion-source=api)

