参考: [Arduino驱动安装失败解决办法——系统找不到指定文件](http://www.arduino.cn/thread-2485-1-1.html)

原因是精简版的 Windows 有些文件被精简掉了。

```
C:\Windows\System32\DriverStore\FileRepository\mdmcpq.inf_x86_neutral_1b9e317b2982c778
  mdmcpq.inf
  mdmcpq.PNF
  usbser.sys
```

上面的链接中可以下载这几个文件。