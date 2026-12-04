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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VOC4KARD%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T122354Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCWF5qr14c9AVS8EnjBtxTffT8Whn9yOSoJpMSg0aueGgIhAK6X9pNA9%2Bu6ctnYNg%2FvE%2BXt8IpL9B6y0jSRsiMBsLkJKv8DCHwQABoMNjM3NDIzMTgzODA1IgxKjB1AmfE5ph0wlxYq3AMuDIW7eVqxkNhtogA73Xlau%2FBNwqQCWkPtXjawtm2W77%2BDjupZQcNBXrBohUmJnHpnwqNuVagTmJZIBLwFrlvZ5m9dIqfK08%2BU%2Bba%2FtXy7YHDFk4VVKF%2FvUyChVyNvBIhW7RI952myKAez6BVMvqQN893T%2BgNroVXK8ASxORriyXuY1puqgj%2FjO%2FPes5vh%2B8B%2Fr1%2FJJ1zmIJ57q9Efbqel%2BjVfqTeF8YwJiyO0M5CU7rQm1OZkLBv%2BF0oGKwDNXWC4e2J1Dp5whRrTTtI0wp1IYsjKzCavHWYL4axATa00O5R88UHdB23IMj1C87OmqqjJW0QcATSgb0R4bwp%2FW%2Bh3BKHseQJ4tAlqc5cwLxGD4maebPrQfASia8Hk21uWgELvybyNBuDXaZ3IBimeVc8lbt5wxtKDA8IQNJKUXVWT%2BIP6R1jAzKmvSRswcMU1Nr5LUa2P4Qaa4ycm6Hlixqhp5Uuz5gWXEGySFhB%2Fvx%2BwwbByHBJdGJJ4h4ppYJy4Cn2ZkZPy6L3%2Bb2pxEi3CWrEwEUiGg1KVMrMC111VoRWNn%2Bz6bTQUIz6kcgnc%2FWZP8NaiXPpH9Kc6v76FrNVe87A08jEUR2J%2B64vUz9gxl4bOozNgN0w6GdpgHWJx0TD8x8rYBjqkAXh1gVgHRmmZIxoANHkhyQTwq2vhlsyakuCrpimAghUifVGJzfcXDy6BHQzblRoPSD2yLfxC8CfKfXNjezoYjkWDVeR0%2BLUaZK1LF7Efd76iOC28uTT7XQqfZ6mw3hiiuZE9ck9ZL9JMgeaNzuhBqQdYRdBco%2BQAXg4o7L7vaRwP4VVnszsJGU7EnZwwMJ0bofWL30XchP51GXt%2BalN3EPCyR5TR&X-Amz-Signature=79f275908d1b7c3b83b0bdc9f4f5b1cbfdf0a04bbbc3acaf8f8889dff42caedb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

