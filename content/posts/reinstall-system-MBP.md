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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QDOVPJVT%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T041237Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDAy8Usrt8Q6THa6zIUZlngRGlCEUHtaVhkg3oROTpOyQIgIv4xwbnWOBqwpEpFclp8DSzL6RRokunr150ZXrcfFuQqlwQIsv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBpNoN4akvLFBbnGgirrA7kgmb%2FOe9eLrlJJ4rT5F7bLZ2AfTbkhMSDGxEOjYRoubVYjapFkQALSo%2Fx8hU6%2FybQgijHD5GUfVYu8aNWwhzRcitLgmVLkipmXyHAxxFk1Ayqzi44Iw1AUOZC4U1SxC7xDMefLlZDVKV%2FtqqDPwW5H6LBrYYuydKPnaLkNC9yNQROycuBW8%2By%2Fc2jcqTf6gOpXBh88d%2BtZj3aestsarKYs5kXj9Zx6%2FXeu7hi%2BrCu2fKv9Qm4IBKwPUvJL04HNK%2BDC2jAek7fi5QzimYVlOMipoB4wFxK5Kd2z9%2FQPo%2BY01WWA6pCDpPPFNHfqRehysid0QPuScTDAOAJpHH34vYvwJdDVyFbaigZTL7%2FTHFswFz0Un%2BR4uUYjdsx%2B2xM8%2F9tdCVjipVV4owHBlYMCFYtlunCGyVVGs7Xa667rG4AhjOrmyggpAcppWIYJgR4%2BIuAN6rpoQziOoAMkj2zynL760efAu4efCWF2CJ6rV3PnXPDE5neRFjrhc7h5bGx6Z%2FZvA5QLfB8MyEwivm4rQwyiyB5kTJMq%2BX%2BSfIjLyhNbh4YRXwBOgi%2FAa7qAivUfwaOEs%2F%2FbbVmZX%2Bcw8aBGTjaUj%2F3W8cR%2F%2Bca2RRQ5ODE0a%2F3boiwMplXZWwhoMD78QoPMFdbQgoKTG5pMMPT1xtkGOpYBieWX0acAIACU9BI34Ieit1VlrUt5Eqdqi8va1Kbc3RUIIPCwNyXeiNU%2Fmjhv9cd35p%2Fp%2FuJr5tfsUqJG9LRXV%2FMHuMUpuu%2F566Ys%2FVBdeSPyuAzA%2BNieX5%2F9Wx2MTT7tG7y2eL%2Ba4QSa3zeYAEQJnKVYjPcI66fCB6zura%2F%2Fz9HyFxgXFq1ys4qPkqN4emSleDKkOQ8K&X-Amz-Signature=724e4fa5107d80e1b79dc170cbca3b2f02c042500c799204cf1e4c6cdbee007c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5f85ea9cf2fa9a9d&x-notion-source=api)

