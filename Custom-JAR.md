默认情况下，启动器将下载并启动所选Minecraft版本的适当.jar文件，但你可以用自己的文件替换这个文件。

这允许你在自己的.jar文件中编译mod。

## 创建.jar文件

首先，你需要从Minecraft获取未修改的游戏.jar。查看Minecraft数据文件夹中的`versions/`文件夹（你也可以从SKCraft Launcher获取）。

在你修改.jar之前，你应该删除`META-INF/`文件夹中的manifest和签名文件。之后，插入你想要的.jar mod。

## 使用你的自定义.jar

在你的mod包的`src/`文件夹中，放置你的自定义.jar文件，并将其命名为`custom_jar.jar`。启动器将自动使用它。

你可能希望将.jar文件仅用于客户端（使用`_CLIENT`文件夹）。

### 使用来自Mojang启动器配置文件的.jar

如果你使用的是来自自定义Mojang启动器配置文件的.jar（通过运行安装程序添加的，比如Forge安装程序），你可能还需要一个[[Custom-Version-Manifest]]。