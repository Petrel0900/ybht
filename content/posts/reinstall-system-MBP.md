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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQZXQ65I%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T040547Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDaZeXcXnX5Y4LyJjDtNOeyxXF7slrBYii%2F9EkvuCHR%2BAiAv1Jx62biDgILu6nScX2rNCNblLZb2qMS4LlMZHw9aayqOBAh%2FEAAaDDYzNzQyMzE4MzgwNSIM7OXQgyQdfY4%2FWLeJKusDYQdQAnvDDlfZpUhYokx8KxMaMsNLde%2FZTViyulDiTPsXJjqLVPYbKn6U99VEly9ck6GMIEmaEtPuEYD%2FynrhzeLPhxw3DzdS6KFDGQkUTphc56v25KaIHKYmgRlzdNXFzkF2Cm0eyJ08H4LS2EyuzmZlMokUQ3qTSRGHn%2BSto3RdMBmKD%2BggcFwg4UmaVkn1uZw7Fhi7YaOX4cI%2BJTKLhkgVVpogK62o58WbnjXSEe19s0UVP%2Fs48QXDQC5fPAPQvDVdsBnEHMeDkyhQzgKMwb8pnUi4%2FL3oSj3L4fCNfyH%2Bjq%2FqVuDRK%2Fig84BL0HJEwQNVpTATUrkvOv6yCvNbJpvMYwaVa3rbInZ9OcDCYmznGcEDZb3j9rnwSZixwa5Qc1FNJNh3sm4jMs1cQt3S%2BTm36UWAyvxOSpH5bQbeCzYDI3JGr46PlHm%2FB%2F3NLkbYwmRDpx%2BV4MNNM1P2OYgkRlcCZ%2BUwTS%2Bzmv1IAmQadMmtZgw9lw06Eg%2FmYgZWfu46eokUoqHODgL1svtRryX1YSpfTOL%2FtgNiDnVb9ZO%2Flc5EEilPhTTaE5gbCWUNo6TK5xSjGYDmzkD2hoiei4YwH9VssguVoaAgELFdTlVKsQgfL2Y7SqJHKWauw4kNfenu7kXoq07IT%2Bf%2FbAUw09q72QY6lwGbiWew4kVj9hF1RnpFp6kef7tcMW7eZI7449qpgxLpIJHnaUk8MsMjKhSQDv9SuiDj1CQGURxn0T70xrYUXPSoip2wvyIbd8yxvV%2BjWrvESwlTzwLOmnloPYw3YCzY5XhE5s3m4NvE4%2B%2BLtiH6WBNi%2FxQDwhziOFvRW642vXprbt2SGv5UyIKI3Z%2B2zg0DLC2svKHp8Aap&X-Amz-Signature=1b76f8fdec14b4ff582b9ece1c875d6abab8761429f685468b411e57a47fc3e3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d52c8aa1fac3fe1c&x-notion-source=api)

