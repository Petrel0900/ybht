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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YQFYSB4Z%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T042129Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHIaCXVzLXdlc3QtMiJGMEQCIDfU7IDz1wzKfJGXWSUV7OnCZgajAmzvtcy1xfw%2BAUKTAiBiH6dE63kpzaS4etA1uBKpFvnoGcDPfB1Guc7jlIhhbCqOBAg6EAAaDDYzNzQyMzE4MzgwNSIMl82g23U7Po%2Bt9nlLKusDrRiyNhLurMszQ81%2Be7IzhHe5SU1l1AkUSmoup9ngSmYWOI5cJeNeFoI0TdwC6mOryHWV%2F%2Fplcpx4rM%2BDvn%2F2mJlKRCkZen%2BhzOHd3kLGRUUpop3ZqDmtbkNhMIOLp%2BHlyziGIoGp2ZCvlrsaoENRf9%2FKJDiyL1zY3M0PKYv8xz9yeL7HT72cahYomXZNUsfAcEiduD3Y8VOo02DLJ0kOMJZd7qug%2BiKgxMaIRd3ugZzADSJZ%2FUgiVU3Z5eyrLUDUMlP4RjKdyiIwhR7WtaeHWqtoIeRo3RfpeEWK%2BZPuozqmcbxBOvENJAjTbGjGM2GdgoSvz2RONr5H%2FG2VdgW4S9C7GP7x9FS3tiQXpVLn2LSJOZ3OKea3eJcMUdrWjQaA%2FB6xiNzcW15CCcizYg2kefu%2Bnc1nty8x0Jc%2FVyxmbHQYoD010PPFayEoIcHSSiRuV9TM4Y%2BBaCcpAiGBw4LE5896zri%2FC1Bg%2Bq22UxmTe0aaZ8ltcaxj4X2%2FFBbnH%2Bq5e7W5jcfDhqggm2qUr1FDhiyzSmQ%2FYezMpqICJEsCCSpRtHAFQhPbm3wcYsJ3o1POF2G5xnCit305DPUPNWyj0nhSlCan%2BX1XU%2Fic1gmrjjlinTh0qNiG%2Fmv3MfJiteGFyN2uYtI9QLSYnZ8wgdWs2QY6lwHOOEROl%2BV%2Bilaw8eY0E07YZD%2BXa470ln%2FXjdbfmijAoKQWbxKAfuLeE9RGPHIXfEAJ8JwqauXhcItvU2Q0syJJKZriPGKf5G1UJNuWf%2FngMMVxRms8s6i8f%2FLi2UXJNgZvDudeG8nx%2B0Ige6lSqncPb7pcGTu0i%2FQOWwSeJqdRMlLP5VeqVWLMnJO4KUly%2BZB5WW96R%2FCV&X-Amz-Signature=0ccc99b265674fee70d26363ba23d0dcee0abc69b0f54900e2bad417e6e0ace1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b7995f03a7d3c2c8&x-notion-source=api)

