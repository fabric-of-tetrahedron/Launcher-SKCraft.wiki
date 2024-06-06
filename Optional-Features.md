你可以将某些文件设置为可选文件，让用户选择是否安装它们。

![可选功能](http://i.imgur.com/bPwxIkU.png)

有两种方法可以使文件可选：

## 通过“编辑配置”对话框

你可以使用Modpack Creator来调整可选功能。

1. 在“编辑”菜单下使用“编辑modpack.json”选项。
2. 转到“可选功能”标签。
3. 使用“新建”按钮添加功能。

功能配置对话框将如下所示：

![功能配置](http://i.imgur.com/Kusclp1.png)

* **功能名称：** 这将作为功能名称显示给用户。你可以在这里输入任何有效字符。
* **推荐：** 可选地选择一个标签，该标签显示在功能旁边（“星标”或“避免”）。
* **默认选择：** 设置该功能第一次出现时是否默认启用。
* **描述：** 用户可以阅读描述以考虑是否要使用它。
* **包含模式：** 将作为此功能一部分包含的路径列表（接受通配符）。
* **排除模式：** 撤销使用“包含模式”包含的任何内容。

## 通过info.json文件

这些文件与要使其可选的文件放在一起。

在这些文件中，它们包含：

```json
{
  "feature": {
    "name": "SomeMinimap",
    "description": "SomeMinimap gives you a cool minimap.",
    "recommendation": "starred",
    "selected": true
  }
}
```

### 命名文件

如果.jar文件名为`CoolGrass-1.0.jar`，你可以将`.info.json`文件命名为以下几种选择之一：

* `CoolGrass-1.0.jar.info.json`
* `CoolGrass-1.0.info.json`
* `CoolGrass-1.info.json`
* `CoolGrass.info.json`
* `CoolGra.info.json`
* `CoOlGRa.info.json`

如你所见，你可以简单地使用要使其可选的文件的前缀。