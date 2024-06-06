要在IDE中打开启动器，你需要安装[Project Lombok](http://projectlombok.org/)的插件。

Project Lombok用于自动生成代码。例如：

```java
public class Example {
    @Getter
    private int age;
}
```

生成的代码为：

```java
public class Example {
    private int age;

    public int getAge() {
        return age;
    }
}
```

由于它是自动的，你需要安装这个插件。

## IntelliJ IDEA

可以通过在IntelliJ IDEA的设置中浏览插件仓库来安装插件。

![插件仓库](http://i.imgur.com/8vEjYp9.png)

此外，你还需要在设置中启用注解处理器：

![注解处理器](http://i.imgur.com/XQcQHk0.png)