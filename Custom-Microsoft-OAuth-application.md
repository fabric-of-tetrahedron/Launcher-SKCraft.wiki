以下是该Markdown文件的中文翻译，保留了原始的内部链接名称：

当你在启动器中登录Microsoft账户时，你会看到这个界面：

![Microsoft认证界面显示SKCraft启动器](https://i.witch.press/WY40qsil.png)

你可能希望创建一个自定义的OAuth应用程序，以去除对"SKCraft Launcher"的引用。

## 创建自定义OAuth应用程序

1. 阅读[Microsoft的快速入门指南](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)。注意，你需要为“移动和桌面应用程序”创建一个应用程序 - 你可以在重定向URI旁边的下拉菜单中设置这一点。
2. 导航到应用管理页面左侧的身份验证标签，并添加一个新的重定向URI到`http://localhost`：

![显示添加新重定向URI过程的截图](https://cdn.discordapp.com/attachments/943616027911135292/943638109642457148/shot-160222-223530.png)

3. 向下滚动并确保启用以下必需功能：
  - 仅个人Microsoft账户
  - Live SDK支持：是
  - 允许公共客户端流：是

![额外设置的截图](https://cdn.discordapp.com/attachments/943616027911135292/943638109910884382/shot-160222-223709.png)

4. 将新应用的客户端ID放入`launcher.properties`
5. 测试登录过程；你将需要授权新应用！