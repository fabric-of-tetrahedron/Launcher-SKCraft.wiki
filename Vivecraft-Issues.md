这篇文章是写给未来的我和未来想安装类似Vivecraft（它创建新的Minecraft版本）的人。（我不知道还有其他加载器，但我相信一定有。）

问题1：库文件

库文件可能无法正确下载。最简单的解决方法是将整个库文件夹从你的.minecraft目录复制并托管到网络服务器上。（你可以弄清楚实际需要哪些，或者直接复制所有文件。）

注意：  
记得将库文件夹放入测试网络服务器目录以进行测试。

问题2：继承

事实证明，Minecraft版本可以继承。好吧，我们不能允许这种情况发生，所以你需要沿着继承树向下合并库文件到顶级版本。（并且不要忘记复制相关的库文件！）

例如：  
对于Vivecraft 1.12.2（Forge），你需要将`vivecraft-1.12.2-jrbudda-9-r6-forge.json`和`1.12.2.json`中的库文件合并在一起。我把基础的放在底部，但这可能无关紧要。只要确保它是有效的JSON。

问题3：签名

由于我们严重修改了jar文件，我们需要禁用哈希检查。确保在启动的modpack属性中包含以下内容：

```
-Dfml.ignoreInvalidMinecraftCertificates=true
-Dfml.ignorePatchDiscrepancies=true
```

这样一切就应该能够运行了。