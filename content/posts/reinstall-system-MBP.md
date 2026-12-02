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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TO5J7CVS%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T193531Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHLVqxfQKNKTmUwuuWp2deFsZ4CehOuxqmNVS8w77MsvAiB1xP3Tf5GTWjR%2FJscYTnuhJZ7oKP38oqeY%2FRh3rb9G7yr%2FAwhTEAAaDDYzNzQyMzE4MzgwNSIMZbvB9TQ%2F88V4GDBhKtwDewmdJl7BEXH1hNq4aO3%2FKJgkNxL4q%2BW5ZFdlcADnabkwklIJLI7NeFVUV98qJuLj9j%2FeT1cHjEaxGK9%2BmfdG0a5WoeNre1azfZR7gXjyqgtRPLmDQFkZdgy0rqhSEwPUJ9ztK4l%2Bl24bODmNhgLlGQwiv3%2Bc4dsTppfgwmnBDhu3Jk25wO9kIzSO3qf36XmRH%2Fb4cDJX6lXaeqPqjuNCqKQBx6gPnTO2ZdVe6IrRIzsUw78r4ZBbkrGwYA4TD%2FD0SuxccOVUuboxkoHx7F6Pjk%2Fd3m7pTlvMVeBqSKAU86KUQLUKCiUjdkoPiRk43PpNPx9ynOibyZXy1rbxlYiuOK5jwd45Sz68QIXm5L0kJbeRXj9vCRNUJagNJ4Yw8u1VDT5GYhyI3k9aTNLT0XuSMzwtUCU5qSkwzwf4wvunW6IeDrJSxx5oFsVoOQ1hOIJw9tSfxO%2FbvXn5dEhao6TDTep5%2FKPGVU4LR9W5SiVbS7IJx0s5iMapf2pd61pC1Do1F9YbLFlOFWspcvYz9R%2FtbWtjK5Pia7x4IuM97mPTxCFR3V33AsEHqCh%2B0GsDjUar0TokmAuVbUgp10Zfet%2F2hz4iSCx6%2BdzehGPY2bLylxo6YZ%2BL3AqMowRvO3kwv63B2AY6pgEYm5g4EY81qcZDTbK4LRuhRhSljEuuSXG3h%2BROEWQhmumCDLN8bjaNWNz4b82SLW1b6E1NfnSghfSBA7p2PGgKPl4Kg2vC1F1KpJK4MtjT1Y6KLteb9xiDSZQxsk3F1zTgbzXrYOunEfq1S13ML3ijCBPtr6jW6p2Kxu25VIU9%2FGe53tCfgj1aTRtsSyKeKEcwtjf2cePYxP5G5gjJ3cTtLIiindip&X-Amz-Signature=9bda3c2417c1e53ac1b55d50a638bc684e464ffcfbd01ae9d0be9f1379f2a3d9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

