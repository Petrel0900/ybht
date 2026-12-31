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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q3ZOG2LQ%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T043926Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQDyre4m%2B%2F%2BHg71PSOXBgswvshC4%2FMS3UEwxNSM%2FP1Y5vwIgAjQ8P%2BjT7m4sCp%2BUCvnBwpLrUsIFmSdgXYQRovd97AsqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDC5YFNO01S5sgyTIgyrrA0and3t01aLXjerDGoD8x6YBKFq6agTUWv2WExtiQFgjhE7XBwxcUWSznZDB62MDpHJ2tlBNlHZVVGjxM2A%2Be3eiZrmEaKKNlutecok3Cz%2B8JVUigX2Q93qGbW6xg%2BYj1rQjsX48V%2B0s4f7lalUofcjab2LX0zXh2MKjZ%2B5yT9UoZCKtzLOfErNUTYVwpRMmD6k8LFa%2FfWA%2BzgXdv3NW063yTpUS7K71kW5eSygQKbM8E3k7qhToSaG58vI%2FOorj85RLVykR8W8U4lEYcOOpiwqsJ6m4yPVr89MHQD9aDX7zCXg8fNVHtKTORcWuzsu4pI1Ip3%2Fv1%2B%2BfB1j%2FNUqYb93IzCVrY5RgPv3WC0Ss6M37DDV5LDInjoyrZHIOQ7mDgv86E4kWvKiz61obpG4vkkY9y3o6rR69IlsIQXW83jkhxL8joi5F3jWV08EBzxYdV47Ec%2Fdg1IS3QEP9Epw40fPQD3GVpkqQffqyDVrr%2FjN1SLhVkKmG3fMCp38IjAjM0oW2cNrcHr7vjc1pQvzwOVfyaEjfsGb28lTxSRIYNiF5COCTEVRABcgGft4NvCgzdt04so638NKyAg3I5bRG9BMhqHQ55y%2FJLGe4r3Prt%2BlhiUdoAB82tGZa%2FncqimiqkhsAcyrKIU97eq%2BkMI6e1tkGOpYBZO%2Bw93i4q7%2FtN%2FHig8sT18TShseJiG8C1F73WeDmIMqEtwrF6ONei2OmqzQV6tyP%2FtrItX7Tv6YMlERY%2FnlfduDm9KHoJhERBh3s71KomR%2BVQjnRKLPzXrk6E%2F%2FRvt5oH9I7Alxli%2Bbhhd5nYU6sJCxoeyFBzvviFtT7dVPgl79E6mto%2FIuMSnGv3sowKAMS955HBv2%2B&X-Amz-Signature=0242c267dc87fed421b754feb754258805281d7a0e155bc7510f7d9ee8beb0b7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cb77b3c59065f4de&x-notion-source=api)

