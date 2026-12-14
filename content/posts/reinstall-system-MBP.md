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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4BV6OW5%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T115431Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIHuKlaJ4K5lx4SifHzn3Jg00BMkDq16F7%2FScWjoLeEF3AiEA3LqNjcUUtRcXXsOFk77bfXMyrzo0Q9%2F6AeIZpCsdkRAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDD2Y%2F3xmVU7ilCVgOircA6pOAvLBk3fYPiwbsRk9mx5YoTx%2BktehOWtoSNQ8OyI%2FkQbzXN%2BVFfHC1ch967VhrRrmG2mR8Y8ab6EDk2GfFLqAqqmg8gMfUhUXqdIWsQ9S3skTG6FXf3Nj%2FaNodwRu5ueSqoEG7x1fuFUVvmuDSz0wO7B2tJowgFqbiiQPX4XN0O2qa5ogJ7m9cOAXm5iL%2Frv6NZeyUMQUvza%2FK%2FlbtvZHfOlFKobs8ZVDYGiW%2BQ1L42L7QBaoVCSlUUbpQcy873LZoYsBJE5JDDYbDP5g5SWUZfoOcovrKstBBqqQVB%2BmMy1nPBbv8cPeN7%2F3CiYhM2UXT%2B6awGkFruKXoQYktHXH94KvFlgFEQ8Ob0IYYkteSAet7VwAVAwkBqTmJYoq8OC1zaXtYqFq%2FZ0Z9tHk%2BpPBYmGI3NAfwzBN0BYFt%2BZTAqQpVd5eblTv2KNF3EExktHlwPyG14bCnbDp7Ur3CYF8ytbpXdcIMfPV30KBnJPF0m2kXRux8ROl8Xa3LBA27XBlyvCZ8WyD27Zyb%2BKCGYdygs7W8rC8e6Nc6Q2s4GAocrE1wbqyNZ7TQlkc%2B5PELthZT3wVZ%2BEnAov6eiiWzrg%2Bj%2FYQ%2F2FTKtDQ7bUTYFwi245OjdnAyp7ZTANLMKSZ%2F9gGOqUB0KBhxSn11C9bN8xUyG3m3ONEadlJzAXg9OOI6EPhVh5iG5V66Ba%2FKmCwoqNBDWbXGdr93fRTK9MMTVvRRNE3bU9VwJ6yuv5PpacvSh2DggqCGJLtN6RSm5trGJPDauF3C6VSJRiz4IrY5MZF490TK97kMeSW1TIjshDMRMqY1%2BVkc7JAmS3yghFiTs0P%2BnP6P%2BJGZbRfEu0yWEEiJE4cY98BnqE1&X-Amz-Signature=78d1afae4b156ec571783215bc13d7d6eb7d05bb7e320651a8f33a57da7f7dd2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7859acd9854d5799&x-notion-source=api)

