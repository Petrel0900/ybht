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


![IMG_0673.jpeg](https://prod-files-secure.s3.us-west-2.amazonaws.com/eff1a0de-3c22-4ee9-a177-21771cde6a4d/7b9293b6-dfec-4966-bf43-20b9bb51ce1f/IMG_0673.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QCDD4DPQ%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T231007Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCp3lWVFHf9jA5mqGw3ietBhtrT28ZfqE%2FeyiRDnyASHwIgaNWgZv6Y7JJF%2Bdxl7jhsUDYVszmvNewrNpigjfqLpbgq%2FwMIcBAAGgw2Mzc0MjMxODM4MDUiDKWEHW1Sabr1xZ5PAyrcA6P1x4%2BxJuG2mnf4vjuJoT0gB9TlG8RrvIOMDqVXQu28RrtvBuSF5ab%2FgQaBmB7AzXS%2FbewTTs%2B3bj2PJyAZAGvbmVzh7mdv3U2aLnmcgXgWg9NLFURsrheGnP7c%2Bq7%2BQr5FtLH857MSV0ltQcN7DIaMUihyR2GScyH0ndjaie9B2a224kqOfqa8W2nECnZeiN55nWZq1%2Byp2hXpnvVCi5sbci7%2FQWgoqZ7c1wJcP7CTdtYgePLBvnqcsiXdZLxidE73Oc%2Fg8korx5%2B%2BTXIwe7%2FCHgRcY1wNCjn1hlO3GxQpQZkVxJK%2FCnE2uK1Z0jixkftYNcG%2BxMXseLpsvsApzI4pD%2FH0IGgYG3x6zCY0fhWBgCpyQKxmi6Vnyr8HoTDsb5pKQUPDmA2izGL%2BfavGs4Tf6Vot9TfXSigkANBYmvGCu8pyXF8FYvfnuZYrounq5u9WL727PcBNNFsuBMS8bmPqAJ3r%2Fogd%2FqM%2FRa1ucy5j85E1snHU%2F6qovVlRV83qhMJ0OYHCtTc563fAa7yuOf34DXhrmJW4zR8nMNqu61NWwlL1g9ks1a1ypWR4%2FXVl3EPDmTDq4D52HvdrpXrsG19MO0w0TFz6xCw%2FSNkp35EI5C1nsRUTknJWyj7yMPXlx9gGOqUBNpISW0C8eEd9a0SOrLMr04MZ3J8lmze%2F6AurprbdeTtdmYXWlPTF73uQcRmOn4YkH5WKs7s9WSrPrhl8ciltivw861rxrTg3Bk8Hg5qO9gBm30AyHiF7U%2FIdF%2Fuyg5n2a%2FYOvCwWMOqb13w5vDv0EO5WUiipqS4KNm9cI91NPH7EerfK%2FtjsEeZfQpDDmni%2B6BQsqvoiIlJ5vnOiE60fvJNhZcMN&X-Amz-Signature=7e94a51731538165c08ecb2dd8409cef3101090dae7fac306e2e288480ec65cf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

