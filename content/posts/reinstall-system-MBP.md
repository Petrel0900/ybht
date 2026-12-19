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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663KJLSDTT%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T032821Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBMaCXVzLXdlc3QtMiJGMEQCIECXWgn82UVkx5inn5nuSYq0q%2Fk0cnmm3TgHNf%2B9MwedAiAqPwQ%2FeyIOYl9zOpz9kjTOX7YYMLqr5hjWH%2FOdJqDkzyqXBAjb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMFbh%2BPIWmw%2F1CSt7lKusDuSiHVSfsSyhcCtrKS%2BG1BzcP7DMrgVTt2AzyWxMTNSSPv1EUEi%2BOJBnb1K7WNAESyVjsIt7dhfVmCp9fukc7RiM9zIOIlsYcc1ZRoZJIwyb4v%2F%2Bb2BTEkEBZLinaLnAQ9N6y7Etbk%2F5Gf4VCcz59WbajfSNcn7GoGKhs%2FbUeOnw%2Bs%2FrEMLJuhPVH0qZ2sdX5t0i%2BevwD%2BzEFNid%2Bi88NYXmmH0D%2Frm5TgO%2B1Jy7yf3V1tLn0cV81w7gNy0gRu8jP2xqRpQ3rQaURoszQZzu3pSL0XtyQ4Of%2BNs7duRnnNl4i64p3HyTP7AF55F%2Ftn6gkPoVAXz42z%2FNrlpmuzJfRciPPC%2BDcsbMx9XZtMMDV4dCwcd0r3%2FQfAJPloFWO%2Fzn7nn2y8sWLjwytOiGIqvNwpbpJwkBqfT8%2BZ9KhHkieXA1dJ7M6%2Bp%2B%2F4C%2BY5aUqWtzjl2Wc0oA80IS0VbJQWTLR4bUktIr%2B386WBom%2B%2Fh3tp1oYN1F3y%2BFtf7WBGRD2q2FPZiame5D7X3hJ4jdNsIs7dGHD1MpVtOY%2BmB478WdSST3ZeLahKdysVsZd%2BxSUWU8C06e%2Bc8ZcA%2BVZMxZSZw1KQOOnfrN16V0%2FWJ8w7P4n0%2FxY3HPKYPGX3nuD6RhyIi0uAcedhHZPc4wI0lgwtNyX2QY6lwFdvkOsLZKPayR%2FTGlA3%2BgZWKe0uHgz0CiT5m75EQ02x9VCCZiqFJEJW0OMxDi0bjNXxr806S0jdfZiYl%2B1xBMTfhYo4PMVZYnMSh4Y1qF1rZogqaIqNegXgi%2BB%2FjEhLQGox%2F6XSiwaUIzkSsPuMFV4UjnKiRNNQKXjTf0gumtsEtAK2ZHS8F9mjXg4%2F%2Bfd%2FIjioboSLGaH&X-Amz-Signature=1f22f15a83695d5b50d3396f148ed9e21a6d6cebea353903c429f51e6390446c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6a20f1da02118808&x-notion-source=api)

