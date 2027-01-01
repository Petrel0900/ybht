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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662NRI7HNW%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T045420Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIQCNjon5WbdVvy36JjFeVG18oNuHehxuJ8ovuEgKBs%2B%2F4AIgfcrnT%2Fo8EZzPeE8KoQSxGZPf29ehRJK1F%2BcPV7CDKw4qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDFaGCvePaNZjdxIWoSrrA9y5ybXvX8rnSr33Mec38arUtqSXpZv5dUmdHKAmAwzkU6VGmFzVgjkAFq5HbDurEdKhUUB2O29s6x7Ny4lApip0XgzLH7Aqda%2BVu7pp%2B%2FAhNel1WDshuDVZuVBj4wY6VKVdPJS%2BtC3hP%2BU9n37W1afpLt6KP8UMB%2Fj0Dzm9TTny7XRGYzlXoU7ptX4gsKWlH2MQRvLdKmw6oBR4dJsUPzpEtuplhTEIroDcm%2B8NF22Q1ZwRN2qG%2BgiPXA%2FVmABPTO3tRspW93XTCbzYfOLstldOTW3SS8yvyEjRXznl5%2FDrdJPjhj1%2FJk9yb6ValFF9DKh0E5PPRZVFPeqt%2FZh1PFbyOrEgduP5pxIpOaUpZppfaE4vtrc01c90AalGFsay28pu%2FOJFeI8jWUS0ng7Ewft%2B%2BVnUNJE8QUelLv%2B0GjQrj%2FHDDt5Q6jrceKAEqQkJN0FzrIevO3lh51UQfoMvkocZPA8X2JICCBfTtD179atbV8ZDWPEdtmYpuLYnFpbAdkSKaPr%2BZBamtCTjqgpnAoQRQF4NotL4sgvB6oR4miwNktXnoSdD%2Bo%2Btuh6AGZh1EvQ1mUPns0gr9XaXOyoljPjmmdiWhZFSQH2vCi3uFTKEYxiNVb2dun9ps1t%2ByEU0D%2BlMNB3litl3VhfLMOrD3NkGOpYBmIdyrQEJpE6rbc7vxUPgReDTh4QArdO%2BmPfA%2BqT0JUusThxTUOoQCsjEWwHMFyTSr%2FfMz2%2FYzm2yelYg4Eb8IapN9RwUc3AM%2BvCrJoJVi1WyzqzAJnwYRZioLEjeQsOydE%2FCQZiSObAGgRIVJrHLLfqKcylt2jmEInYDd7M6jNWu1SjsJa%2B9dsFGfF5S86QJp6Vc2s5O&X-Amz-Signature=26a2e6b03e0c22bbf0d0a7991570d73be1d76c559bdbc5df26a3948791d823ab&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=caba846984434eb4&x-notion-source=api)

