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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662TOGPBBM%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T053653Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE0aCXVzLXdlc3QtMiJIMEYCIQDfol9OnH0tcr3OjWzgpzbCHffOnfS77rhW%2Fq%2BULk5u3AIhANf3f7%2FgN4QsrneOIBOVOwE8Z33MmTu7wi2rLv%2FQ7XrdKv8DCBYQABoMNjM3NDIzMTgzODA1IgzaDFJStW8bJxeurEMq3APV8QpdyfEofw0NFi%2BVGhA5%2F2jsgSq7B4MA%2Buri8FeCQC19Am5Z0Q%2BR051Tjq3valYTczjw3MMmj1%2FpRf9Uu%2F9%2FhCbzq1ABvZAEHtXH9Tvn5wo2g0SIm3qrdw%2FfdAgLfJRTfjJdR3YLHxD9Azy%2B3Y50X4mv3AoNMQ9WD6YKehapTFpe9lrxPLMEEFgeu0CZt2NG19Xw79N9MTwa4D7MDJ2k31UznNxMX1zYCxHad%2BIYzC%2BfAmI380QqZBpynbfM%2F%2Fu1x92cB4W4j1P2eI%2BLc01uofu%2FjwcMSsmcHS158nGyna%2F4%2F7DxWhyJC%2BM2cndLABy8SE5b922oLAr8fclW5AxmPqmzocz6z6HGZsy%2BtoEvh%2BKXrfrpE7%2BXJf0tHV9fUFj90UOdE4eLi2li4PcWU%2BErMGx%2BjVVTaxP71IKcYES7r8CSIT0whDqpDp%2BDDmYHbR4qsaaDcNY%2Flxpiq6iT2DDIiHvzDMA1TNt251Uv70BDZJqR0MiZNFIx80GoAmNJQjRwCjH%2BIaL7ik1kUTyo8jmygD8RzcV4X5Krj5Y2StmNLdJfPQp2DzRy1rVcohdvYfjp3y%2FshRv2dIftOK1f1WMY4M60aWG4xKRWY8lynzRhuCnpejFI5b3B5nBlGTCRirTYBjqkAZqSCItep45rxPhUUs5UDNVPzVta5R%2BedldNZi9IPg0dbGxD%2BqFHqFtGNGfTNwmRTj3POm9Cees37P2TbJIkcugeWekaV0ODmNVkhiFlTSLhQMfM4Ni26%2BeartfuHmMMiOsX29arnHpVwcH4RnMsBXa3lDa0Os%2FQud0nA06NlNo1L6XNTm2Nr0V2IzU3tkIInEAt50YaUieL3W69TI4QtRrSI543&X-Amz-Signature=bfe4dc5c1506671114b52e72df9803831166e60f1cbb50ec91baff087f920c58&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

