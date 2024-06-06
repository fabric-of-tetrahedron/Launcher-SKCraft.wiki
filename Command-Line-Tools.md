你也可以通过命令行工具构建mod包。

## 构建Mod包

从`launcher-builder/build/libs/`文件夹获取.jar文件。

```
java -jar launcher-builder-X.Y.Z-SNAPSHOT.jar
    --version "pick_a_version"
    --input .
    --output upload
    --manifest-dest "upload/your_modpack.json" 
```

* "version" 是你的mod包的版本，它不一定是一个数字 -- 每当你想推送更新时，你必须将版本代码更改为任何以前从未使用过的值
* "input" 是包含 "loaders," "src," 和 "modpack.json" 的文件夹 -- `.` 意味着 "当前文件夹"
* "output" 是放置输出的文件夹
* "manifest-dest" 是生成的manifest文件

![命令提示符](http://i.imgur.com/Nt7nCHV.png)

现在应该有一个`upload/`文件夹，其中包含生成的文件。

![生成的文件](http://i.imgur.com/LLkHRSk.png)

## 部署服务器

请参阅[[Deploying Server Modpacks]]。

## 生成包列表

没有命令行工具可以做到这一点。然而，packages.json的格式非常简单，所以你应该能够轻松地自己生成它。