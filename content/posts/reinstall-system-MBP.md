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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RNIUK33X%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T040742Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD8PXGasgMTfywb0zgpFCo3phx%2FnZiquIekceKjxPeDXwIhAL3QG7Ddq39%2BN7wN2bxNBmN6ck8I8az%2BSqE5MMG1oNuSKo4ECGgQABoMNjM3NDIzMTgzODA1IgzqiXvZ49dKeHOqQB4q6wPRGZi%2FxsKUS3NiZzrhVt7g2%2Bxm5xQq4nY4LKREY19UUXWexrxogjQctBWK%2Fbgo3VTlZ1VcUHRgbDDqqtwbfP4LOA9szIwag2kehhNHqLbi%2BB1ZgDqtC0kwHui%2By5nC%2FuAuSV7%2B2jo4XDP3cSgGt9p8DbuvsOdMq6VEbI%2FxwPk1GCmcnrpeXzzZLravq8gRkZ86IIMcgGE3V6T%2FRAPmYVn%2FyK7vAWlR0dzWLNzERn2oPElXCyg%2BzIgN1JESromc98qLhlsJMKqNdlyPnclFgqpqGC%2B8WfG3KUeE5p0Sv4Gmzqdc%2FC1Pht25NiQI52I4BUrX4rgVFZEk%2Fp%2BcIJoCwX1925oPmalEHMQNMNLxxD6OfEcXCgFC1pgZUVkicmuk0EdvG4N3fLe7EZqvKXx31NE6A%2B8hSBKD4aNeeugN7gQRsn7sne2Ne1ZgB78S0g47wiyfTAheojcE1sbl0FftV0aSbv6Yof8dtqxDdy60u9A0y2X%2B1KqWefE9CyLiwh2qqFD0yOC7nzfCySC0QHd3C84YpRIrrSt8%2BFEluzvMOjMSa1ym1JqI5G2Ts00EiZt0uJX2KzYxEHCj2pQyAqhkJoASf1arZYlXh9bNbeAOmBADBtdRf%2F5BAS4uarxyzHNRniakHcpwEmf4AQ27kTDh0LbZBjqVAVCSCH2Lsl3AI6tZxv6GESZzuPiICa%2FwNfaM1ZwEEUs%2FIx5whL7uJIobcHxDyWOfNO9uWBObBdlRH3PHwZ%2BqIIvW%2Bg2xE3nAvhMuwMgvwCH3ed679WqcyacvvxpmlJGW1FEPUL%2FHyJkdvSQhbvIwm9pLhwW12uD%2F28vn7P0w9TIxOWPgjP2GM9YkQWqD5eyosXSsAuoH&X-Amz-Signature=e30b5f6f0e35153cf9f95d24f2d8f026284fe3f380dc34f27b21383b5c485ae2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5602c8350094d52c&x-notion-source=api)

