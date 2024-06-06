启动器接受一些参数：

* `--dir` 用于调整存储文件的目录（引导程序将其设置为“我的文档”/主文件夹中的一个文件夹）
* `--bootstrap-version` 由引导程序使用
* `--portable` 告诉启动器它应该在便携模式下工作（但是，它不会改变目录）

此外，还有一些可以设置的Java属性：

* `-Dcom.skcraft.launcher.propertiesFile=path/to/local.properties` 可以用来覆盖launcher.properties文件

注意：Java属性必须在`-jar`之前设置：

```
java -Dcom.skcraft.launcher.propertiesFile=... -jar launcher.jar
```

而参数必须在之后：

```
java -jar launcher.jar --dir personal
```