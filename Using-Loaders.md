![加载器](http://i.imgur.com/jmaINfZ.png)

Forge、LiteLoader、Fabric等mod加载器以及少量其他mod会对版本清单进行修改。修改内容包括：

* 向列表中添加更多库
* 添加在包安装时运行的处理器
* 更改主类
* 附加或替换命令行参数

构建器当前支持几种不同类型的加载器，并可根据需要添加更多类型。以下是每种加载器类型的一些详细信息。

### 旧版（1.13之前）Forge

在1.13之前，唯一使用的安装程序样式是旧版Forge样式。使用此加载器样式的文件包括：

- 旧版Forge安装程序
- LiteLoader安装程序

### 新版（1.13之后）Forge

自1.13以来，Forge使用了一种新的加载器清单样式。这些加载器可以包括在包更新结束时运行的额外处理步骤。

目前，唯一使用这种样式的加载器是新的Forge安装程序。

### Fabric

Fabric加载器处理器是一个特殊情况，因为它是特定于Fabric的。
要使用它，你需要找到一个Fabric Loader jar，目前很难找到。

获取Loader jar的最简单方法是从[Fabric Maven](https://maven.fabricmc.net/net/fabricmc/fabric-loader/)获取。
下面你可以看到最新可用的版本；在列表中找到该版本的文件夹，然后下载`fabric-loader-VERSION.jar`（不要下载sources或javadoc jars！）

![Maven元数据URL](https://img.shields.io/maven-metadata/v?color=forestgreen&label=fabric-loader&metadataUrl=https%3A%2F%2Fmaven.fabricmc.net%2Fnet%2Ffabricmc%2Ffabric-loader%2Fmaven-metadata.xml)

**重要提示：Fabric Installer更易获取，但它是版本独立的，不能用作加载器。**

### Quilt

与上述Fabric基本相同。 [Quilt Maven](https://maven.quiltmc.org/repository/release/org/quiltmc/quilt-loader/)有加载器JAR。

![Maven元数据URL](https://img.shields.io/maven-metadata/v?color=forestgreen&label=quilt-loader&metadataUrl=https%3A%2F%2Fmaven.quiltmc.org%2Frepository%2Frelease%2Forg%2Fquiltmc%2Fquilt-loader%2Fmaven-metadata.xml)