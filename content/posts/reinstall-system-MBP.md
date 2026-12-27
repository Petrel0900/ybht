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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RQSRGDBF%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T034825Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIF%2BoPBq0hzRGlFNc7vFAv%2FGylfXEi%2FIVdBIxQILtvYl%2BAiA7WTgjSNpEUkTP9qrkS4ryf08OF1w0K5POXkyhZzV%2FnCqXBAic%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMtnxg6GwBffl1tHPbKusDk6ZWJnKJwp5RWCHrOtxXfx5TgJU9s6pg6A6OPcQ2U8kZ5cdYEeZgC1ECMLqs48IQtHMeqAVroYAI%2FNsW69WhtQ5A3JrhvEti3fO6StzUoeIzUTrfgeTXjdboS8xzQ%2BkvBdXzekIBzv388apn5YPQEd%2BRNjkPMpe3GhlATMmIj98GUR6HZvrFgBUtemAR%2F53OCi0MFn%2Fx8%2FbrtDQi08o3gXfuUfxABgZcWZvTEtCn2qNak7ShekvphmfbUUq7svJ9mZ3cTCkh964jABc76spKnhBDC61KvoVusAeOOKwjEQa26r45w%2FaQ8uhv0OcXvpy3Tk0xipY5EAUjZtBM8S3TByMkuCM0dGvM7JU7E1Z%2B7CBk%2By4bFLMThQ7pqAyx4csVM380NjoDHVBU1kKHR1GLv816g%2FHqnKVybzK9iE78A%2FpH75x9xtEuWyQ75jmu9u0mBM6iJ4XgW8eTeDkxi0M9lDD7qRYR2SFEGj%2BRKDswmXfhGvKcVTz9my7D8JM8oxe9IipB9XpQg25RMU7rRAdtwlsuRWRE6WFro9sjvnsLQaqcFpBUSnra2GY9Mxy3WxedjdSyy6d8XkZpMBmJBgBccUNoguSf8NEg2QVhHB%2BkUa6%2Fk417c8MP46UK%2FaZH5X9IFrnZhqfnuCc%2BwBgwj%2B3B2QY6lwEDdIbxRxuvRR%2Bm1t36Jm2yI7GAR64UzBTwMtsZnrqaoEKWCERer%2BfM65zo4TRfNeAQj9WMqxa8hen30LizAFyeY59LW18PgoB0euEGy40OfpL1PWPtoufXEtOepwWyeIxoS%2BSDf9wPart38%2BZdAK%2F9rISZsQXsUTeh9B7%2BwFj8I4e92GQqP%2FuD1EErTeFB8T4xLXpGVLQc&X-Amz-Signature=659baf29e162a8f41dc4feea059addbdcb1997dac5e546c6c37cca9adecd023e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=06ccd271c6c86272&x-notion-source=api)

