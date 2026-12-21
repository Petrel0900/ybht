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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQZFYS5W%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T033117Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEIaCXVzLXdlc3QtMiJHMEUCIQCbhb94itPtv9LETvl8G9Z5snZCWVxcaPnv%2FjBOjbquXAIgTQgZwQHp%2F77llDF7bKxRQ%2FeM0LjYAY7naF9YCUuOnBwqjgQIChAAGgw2Mzc0MjMxODM4MDUiDK%2BonEMCewkIjXKmWCrrAw1yLGrkh9hazjgDnY12dFf9tfHZMagV85Prv0KrfSRS6II1VN1BMWtNQSw6FYdbxnvv8Hjmn6xU5LnXFpezKuYQsSZF9h32uFCglQESd6ZtHj1kDvIeaA%2BO%2BxeSSwQVY8C0CdylpWLKo91YTqGo7S%2BJXSYv%2F3lQx79cMZkQXrw%2FHODg3UE52%2BhB69jQQe%2BO3u4X%2Bi%2B6rf9gcVEFuRBDZOs4E%2Fyr2ZpwBzPT2kYYZff0TMr%2FnmbXEIqWrSf3aZOLwVhoc7TDmvj99Z9MiC08w9GsVtDee9fNRzk9MbSVfC8M2%2FVYDSnxkJhUMPYgQK5E64HWjsKworyhrRVm6Tbfu582iXq48ZzY541FJ%2FdNDUByo5y2qcdI%2FWUrhkS%2BBHL%2FeNnj%2FiZ2V5fS8HLCZ4J2u4VhAwb3zB5Wwv2mrSZj2NxhIWx9iX%2BG0%2FH%2BXwgvlzmL%2FqosHcNuzSYH9amWQFTxji0WzH%2FtLSXk4IJI0Fq9xmXrMgad30IXz67J63Mrf%2BjVq%2FgWBQE8Fd0lT%2BtZCfWicB%2B07Z%2BlKF2zn3LP59oNdrx1dWdHdicYRnTIqECmcCRYp2drwtFi4D7Gj1bb1Qv%2BatkFBsyJjsccf7dNdlP90cFz2BEl7u1tS%2Bl1X2ZydKIfXRWiHrBBq348gaaIMIOEotkGOpYBikuoiaYjr0pKP89GUmg%2F3YUStJMVdaca%2FyQ7Ebqf8urGH56dTQVKPoQQVR9Ge0XgocyLV0HapCxNSVh0XsYjzU%2Bmxh4uRO71C3hLiP67AaLRQoNu5qyAWmGwklMrxC0A2IrBFqiVppl0VwS5sIZFS%2B2ZOcnvw84W%2FHlzaanSB2WkNsdV9uva%2Bsvw9cHEzhy4V3miPeGI&X-Amz-Signature=8bbd89fcfc3f5a28d8d71cfe9b43d2aa6c7be832fb9e8d15b9b3ab4e1025f4ce&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ddfa5dcd005510fc&x-notion-source=api)

