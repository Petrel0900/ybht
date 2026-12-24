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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S6POSC6U%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T042855Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEq311meHB%2BASeYRmpDoLj4bqqJ2rTHK6TpBOGwJrM6vAiBAcPkA5CaFskbJJFW%2BgUg3emLbNov%2BrmossMdOiZFtRSqOBAhVEAAaDDYzNzQyMzE4MzgwNSIMACvEJLioC7729RwTKusDrkplyPqWGFdDuqSTvUG9HgG07DwmAHtzWOTcQPblrK%2FuAH1bHqc4cywo4YzBLZARQcYx5PJSe1rAMFWHnSm6aVTvY6%2FMARRKd6zfAogpsvECXO7NYtk1%2BlQNcrG2c3al30VPkAiFstmBPGZIqdO9kNThRyYxfHp5%2FNUe80B32N74sYPgFtX1G9cL7lL24NWP1LlCFwr0JOjt%2FhrwluNfwcSBV5CMopUVTrHlUdvqwHbCxMAc99nz4fkCb3yHNsS9ELx2IAsYQUGXo8WxUaafjpjN%2BF5Rqv4PcwtPadavtexON3s0oF9%2FyE%2Bpqwq0F88rk%2BBG2de0O9qslOmgemrvFGQslSCARyZVmY4m%2BwS20gJiN7jR7QjIyH7nBmfwJEKJUIPUJQ1d64WoRbWBw5QoyLRQj%2B0fZvJ%2BYX1UXyMuGqwVcLw2E2GqzDkaHm7Z6f8rjZgG0N%2F5YsXjl1I8ZmBC9Hs%2Be2jUATXGcDiZKoCOQR5eOq2lFhTqWTkhDdVcuaPdc%2Fvpzf%2FLvkPgQydKGL21Tj9a6K6HlZPwoJo53%2Fn%2FWPZ6%2BSsN%2F%2Bnt6k24yEsUkuyRkqCgEZFjLkSqh9W7O37wXWyRvnPiTVQusa4rVhR9YxwuHzj898I2oB54neNLglKBpcayoICsNnRdpmAw57Cy2QY6lwGXcf7iKzThwCGcJKuO%2FWrkGk2Td27sM%2BVW8Xik2E7QsiZtaFGUICZqhuCTFlvCa0CN%2FtybGmvG%2FCnYgmvlm8eno5I5Vb7D9vBI3SgivmqxpDRgOwwaF9LPraQ9YOgQ1jopOKv0FzSfDT8fU0KbZS4UZwS1%2BRfOW4aLDHGfhBNHelSG6ezvYiGupvFjHGKyzCFNC0ii%2FtM%2F&X-Amz-Signature=b85c865056d9c4eb5236f2030ef549deedb1bd1852a4b595df0d4688e6db20c5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=35d506e2ef98e9b0&x-notion-source=api)

