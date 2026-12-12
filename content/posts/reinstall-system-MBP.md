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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WVKDLJVV%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T131510Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQCKcu0gwUz4CSI9cE9li%2FujtGM%2FhIIUFGbU090PTZ9XzwIgBE0CoQvTLud65Xz3QvCA0ASqrfRfmz%2BAGIIr7m5hfzgq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDKu6Ipa%2B6ZOUCOXUDSrcAyXQXhmNKqgz%2B4QhyVV0HEE9Br1QA9rMOJjiW7PU54Jk5YPzi0usfql9zKIrDWDHBm0sQ5C30xV0VIjoOBbaG9z5FCBBroAk69GUIPrRTYz8W3a2L6PiaAWSAUEOxY%2B50T15ZhvCQ8IV27otULulCvk8RL3YUqif3m3QNVQkHW0nHe17SpQ2T6p%2F8sXu3EW1JroDUjv2yZEpiJid9GM%2FGe2l7ot2t3vmdelF9s78YrVR8juxxD7TzovGkN%2FD4ysWb1M5tRP1X3ILqeJEiJ3vmndTTRxczLiZgqR3B9oPWwi%2Fi7Cu3XbhCb%2FklScrN7ItqCNXu5xMj3mNcYMDGeEMm2U%2Bnnpvew3wsGJE6WRsdp8QlwAFuzuA7KSnpX92N5K8mlBbGNLumPG7BzAwoYH3gjdpA9boUH%2FPrHvsoo1T%2B9lOM3A0Nb6CAgEdechCUQEOmVrYP%2B4KTbv6YyIOrVgEJ7LUIPcPeDS4zYPP41KYIb9qUM3sRwTmYy2%2B86je7zcd47qJdKtHvOV4LPBoK2cY3y34HEa32dZ%2B0rsjEzFp8IAQ9K1VNH%2F4aYl2NIkEnCeTDSPmdoOy3C%2BPkKaGfaO4Tg2U1r3hYm1%2FChDwKJce50hdlyvaCMVdOBpLLzVQMNjm9NgGOqUBqOMC79EJSUOtUU9h%2FVU9bnu11aY%2BVb9RhnOLDQgR66a0L2IRvZxUuxTOh%2BTtUv6ixi4L8jVZHqID8mN7lcl46y7bWdOlbbqRtmISCkGIdGoB2s9NWVg54pTo5jST9Rs9s0pLEVV99SuWWdNHz6BLkjMFNg0Dyb4rZBra0HNgHlMktApadRFjpFgGiFDykFTWi30A6HchjZOlaXsEaB9Zh9068vev&X-Amz-Signature=95cb91da5b733e5cbc0c0d30947ac9cbbaac1be0b70006890cdd052365531a32&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d56e3a923ae6bb7d&x-notion-source=api)

