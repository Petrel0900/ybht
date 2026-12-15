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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RUVCOZHD%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T175333Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBWlaNgd7NeOWvefhwUIsJmOPBZoPHfCRtWmq%2BQj66nuAiEA1tVCJmERpaleP9o1DDuZewoQGOfh6w8bcFOSNDOTc%2BsqiAQIiP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHjo14LrO6aCzjgRkyrcA%2BOko3JN8oo1JMnQv1gXLpGSUA%2BNKBFGOhh%2B4Y9H%2BSD%2BdroRqJ2zYC0mLQfNUSc75VurIZ3Qj589i0IMcmDcQ2905Z1tDU6PTav5nvdEUjsPNGvx%2Bxr9LZJEERPYomiDbUp3KjT2u5BK0EDOWtfjKGuzbFJ8Ge3OW1GbyrKS%2B5Jp%2FPLGUwbdAmPqJuBuRrPVstPvkr7E0T%2F8jqMTk0Awdm3iLcnOcouwYGIGQ7tJWfWb4aW9WgPcO36aaHGLJ5%2FKJy7HA1jChNnL%2B2m7CuVrFYgAFLYOBezqEN5czUdC0q0%2F2sx6VgsnEIiu2DChoi3%2F6kt%2FerK7aKMk1wIQQ5O7ptyGcZ8S8Achab05suAviydqmSSYAjoBNOYcsXAVbkPcTey5R89KNwASmq5C3zx2N%2FxfEhBexZnsigFQZAfu3d7IMokqzWP9PsORWHzqJ7985609IWSvlXmAmFJFzOt39wC%2FPWsr03IDb%2BQHiPwndHLGby2v%2FxFrX%2Bor6UNqtiitZdh7bmEmArkmO%2Bud6ln6HlHOn2vBbQebmU4l7XN4TImhD7Zu%2FwojcRSEJmgLPanPpncj7I8gVzku1GH1NfW%2BtjTm8tV%2FXfVWsypx7cOOaGz%2Fke2S2eHdDWImaJwyMO7GhdkGOqUBrcUKTj%2BjbdB3vxBkVV9JFtf%2BsIRju%2F1CUcN0CBargt8EZ9SgVSMrGWkg%2BPVogElgOVEF0CVCgE8yyDGsSeM02BYHyujgYSEZ4U6Vz4FejAAF1LPaaA0OJ5OlgO031%2BjzNi7F9yHNDODAfhJSJuxWN1IasoCjE1giD%2BZTJFCxHbGgXj7tRnOWm5NKKUAJzK3dvScXz9jxCOMR8lKprvjHnJxnaL%2Fy&X-Amz-Signature=16a542f94b0488a70d2a0a5a3608430df5193c54c33a1f9c73eb6922f97c3746&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cbb0fa30104831a0&x-notion-source=api)

