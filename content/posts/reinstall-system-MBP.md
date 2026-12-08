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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZOQZLO53%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T092007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBEaCXVzLXdlc3QtMiJGMEQCIFaBLEjKDLENeuq51QInzrBfQGboh67ZMRTX5KwY%2BrAEAiBy60FmXalLzJtugBXex8vy4%2BR0xJgBspoWDBLQJRXnLSqIBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMXRz4BNqomK%2Bm%2F7NnKtwDZ5mfSs8tEQP6iRL%2BbvLLzrXnPKa73%2Fg1r2Ap%2FZxPDNfdVmC94ZcPx9fF26FviUJnjKFA3XV1FiSYI5oeqTqNv0P30pTqHK%2FE3ZcIiJ%2FLQLguzdxn1DwHmJPIlm1ZYFTdh%2F%2Bs7cu7uqDc7yETzGi1Jq2JyVozGKN3lIV1uUkhj9GXy2oORIXt7CuMB7m8%2Bk6oVlfBi7sPzDmfUg6OqL2abVh2cSAQeL3CHHRD%2FF2u3bKJMWvVKcluv3UXC2I0hdG2WHUEJW3GiTKG1ajKBqWWgfuXHZHTTanrRu4LnBNFMpssgdf2dOQgIn5l3QOPBGlNOzWNQCBAVTZe2jPBFQU1qGCP7rqGUPJafWj77LcD10ckdQgDnOfMhfPOeCYBS0uBXrZwcD%2F7DmyKklnYaIxDk01%2BWCSOyjKeYLBHrV0rCA38HHhIZ5RgUlbf3OaRX5fXVXLiJfiQLNmXtd98%2FpZKXh%2FseSFKmaPOnCu978VrldJP8QPtUNa0Zk9ZkwAo6nwsEsstMUevc1JA1R9cQBVZOSZb2XLmmH3bPR9zaiAM28Yeiy%2BAKZwtoFDjGAdWo%2BOLsCP4JwyshyM4%2BaiY4ohze0iANmgEFZdZ8i257JCLMh7X4fo0Qfqi82InXx4wmYnf2AY6pgF8KiVEW%2B36CuNr34HweVonXEcUnU4Y41i%2BfFZptPyIjMPuFKJUUZXeP6kvE36X6Q0rpQtk%2BteQVWxcnMMFiqoW3K9cpelckYw%2Brh4kKEiMOGSGhYJwvJOwNzcRQORGrOkF%2BUAbl%2F5CoJ%2FOQgbjktIxW8lJTLsKeCIXLQZkBM%2Fs%2F9h%2BLbuYYMLvNCUsvop6XOr5g4titbBKJwwu%2FR5eZTarwVd3QyGs&X-Amz-Signature=0f4191d3e999869de1d4f06cdf1a9aa5559ed874a8c0ce051d1a1ec9e74fa215&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

