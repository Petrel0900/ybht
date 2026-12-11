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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663RWNPMER%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T130734Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFwaCXVzLXdlc3QtMiJIMEYCIQDSwmhAgCOS2HL77mRuCiTbSJ%2BlzGN8QBKatGk1U44OGQIhAPLAK0UQ6VQLmRz%2B5xysIF7MNbc5yRlnLdkK7lV0tu%2BYKv8DCCQQABoMNjM3NDIzMTgzODA1Igx3udLd%2BgbHeiEa3KQq3APTQzLB7Bv8OI2w6%2BOW1bqBBgNYdVYnW%2FVWPk3hWcNaa29OA5K653c6AKwekdh3gbd7Kyb5IgdZ5%2B2Xx48Mf%2FRsKg7lLFLHp%2FBXojqBg504XmRpgm9fwsLTrNNni7U1psGpOmPRWvft%2FqCHpzAM86SXAlr8YZS5bNAkyb%2BwnHNMXUJSEc4BVKA549blh9xsadryfuhUEuGisD%2B38pfsuLsH4wZ%2FwyMlosmi6NQkQg8WsfqjTany8jpn3w1Qn%2FpqDV2cHRGxp5FNzEYcpjmWpt3x3C7qOyujvMXccpLC%2FHkXdqJQuWT%2B8wiEyLBSZ0jwTSXmriRDe6ALJjvMPqGvX6a74baMEiTGdjVNWeP1wTi2dXYNeDDGHTVHD%2F%2FCDsa1Ny3HQ6%2FoD%2BUl%2FlhKwVYZf1uzUoWZ82XmjGvMu5bxB1e%2FLj45MMUvC9M4%2FYm0aJdCiXa5ZO%2B5Nenwl2RQAYN%2FxPxVOMKdJpPAwOrbykfkzEcw7YssfS8bel%2FR2171moLDBBovYjcyQ1szRufY9iHOnKCyCuxSqmjlVU2%2B%2Fx4QlNrjuBcfhr1H0Co5aD53z%2B89h7gEhxQtETppSaV63yI17WkklYAFCxKrUiLZjUG5YjunTbagmTzeU9uzaTGPIDDixu%2FYBjqkAS5sXAYAqdQfs%2FBuNwqqvUtOIrrul5rviUsZ51O%2BRx76YBTip5Kbh998gHPJacT8PlE7%2F%2B8NilauM6TjX9RIOKvjxiOJHLbn9q3uqDvp2qTt63P2bHwj4b1YXk%2FZyFWSzIjRC1ieuIyC3bVv3naeAkPeNUEDrLIz6n4cXniH5D11JzRp%2F411%2Fza6DxOG3K8r7MOyc1b3tUp2nsl%2BAG8L920vNScx&X-Amz-Signature=595b9e51d81110fcad977f3de7c413059c6149f71b88361496c2f88aa82f57ac&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=efce0ce55f20a89d&x-notion-source=api)

