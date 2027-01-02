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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667MMCDXJS%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T042542Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJHMEUCIDJOu9%2BDrh5lXaJyYVh%2BBi6BXwVqWBQ8RvC3CqUtgrDPAiEAy%2F9kqehtIgHem%2FkoE%2FNkTFRYzIwNaMLHbQBUZly81q4qjgQIKxAAGgw2Mzc0MjMxODM4MDUiDEO%2BnaBgicNNfs3BoCrrAwGFVNMQwAhSI1HIa3wPll5G7te7v1m6TRJUEpurPZ9iU0fv0t4WgA3MGPE9PoMo9rcG2UJL9qVw3LmqtEWvrdaQdh9UmKyLaYZkDMg4Pv7LVsRxZHLbUZC4upIMXWPo9qAdp0CPZVhM9D2krca1o1dVBB3qaWl3Jr4BEPcaqH4TLEsuINKLjTB7DOQRi%2BlHbCh8C9SgLo2f8L6GrdqSDF5fTYHpSlm8%2FHPhGIvVC6B6Ykl5qJZ3%2BjIYTemRp%2FfOpQiAelBB0n1agd9xp7ypOYROvHhqvBbzwttoW%2B%2FjaMu5sG7RjCKNdj1%2BOHOccdh9LV5pyxWxI%2BfExIm8RL6pkXI%2BVj3SCwdDg%2B%2BRI6c1lXFwsmhleZ0rZqYCSnWgIDsZiBTTwJx5diivYi1rjKZU5AaC8zG2subSTNLB8d4K8YToYVr8o3oa%2BKE6MgcYVC3r6lHqRveehYGdmsmuRuTwxuR0SSy0utdYrFuq%2Fkm%2By%2FuRB%2F2cRqWcKWyyNdIeicsg4pmekVoI2IsDuXOPj1mFvWP0qF%2FcHdrtqDRb5DBr7Vrf6EYYkTTKbmRI2nnhSorJHbsp9lV2ugt%2Fsn83iyaWEz%2B8I65qE%2Bz4pZdNRTjM%2BDxC2mA5yDDTUSfPc029FfRCWDWFatSepqc7IHw5ML3H4dkGOpYBmwhkOLo51uBQoBcN%2Bl2%2BrfaZ0R9CjyMO859YSlCYvVIK%2BiH%2B3wDsQj9SSG1X4C%2BmI6tRItlv%2F9bCfN002ZCLuFQzPGAv2BK%2FmKCBCz8ldK2PtxQaW%2FSM2SmETLnPhnjf10zbiv4wEucp6dg1eOtXdAj68zyfCIcOAZydD05jFGMFq5UjWiXOYSJLjjodTxo1eJ%2FyWWNY&X-Amz-Signature=99e8e9e14613c31308608943551cd4738ba8398dd8efede9a99a25ff4bd7e8a0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5461a35b0cd73113&x-notion-source=api)

