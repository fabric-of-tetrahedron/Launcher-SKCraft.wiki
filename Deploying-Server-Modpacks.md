以下是翻译后的markdown文件内容，保留了原始的内部链接的名称：

服务器部署工具可以用来创建你的modpack的服务器版本，前提是你已经正确标记了客户端专用和服务器专用的文件和文件夹。

然而，部署工具不像客户端启动器那么智能：它不会删除你从modpack中删除的文件。因此建议在部署之前，可能需要删除服务器上的整个`mods/`文件夹，虽然要确保这样做不会导致数据丢失。

部署工具也不会为你构建服务器（如Forge服务器、Cauldron等），因为你可能使用的是自定义的服务器软件。

## 通过Modpack Creator

你可以在Modpack Creator中使用服务器部署工具：

1. 在“Build”下选择“Deploy Server”
2. 选择一个输出目录：

    ![Deploy Server](http://i.imgur.com/itVjN5K.png)

## 通过命令行

从`launcher-builder/build/libs/`文件夹获取.jar文件。

```
java -cp launcher-builder-X.Y.Z-SNAPSHOT-all.jar com.skcraft.launcher.builder.ServerCopyExport
  --source src
  --dest /path/to/server/dir/
```

警告：对于`--source`参数，请记住给出`src/`文件夹的路径。