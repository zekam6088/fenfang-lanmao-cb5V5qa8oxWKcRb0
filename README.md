[合集 - WebKit(13)](https://github.com)

[1.WebKist Inside: CSS 样式表的组成2023-10-01](https://github.com/chaoguo1234/p/17738511.html)[2.WebKit Inside: DOM树的构建2022-02-21](https://github.com/chaoguo1234/p/15811950.html)[3.WebKit中WTFMove实现2022-02-20](https://github.com/chaoguo1234/p/15916187.html)[4.WebKit Inside: CSS 样式表解码字符集2023-09-30](https://github.com/chaoguo1234/p/17737902.html)[5.CSS 样式表引入的3种方式2023-09-30](https://github.com/chaoguo1234/p/17737561.html)[6.WebKit Inside: CSS 样式表的解析2023-10-02](https://github.com/chaoguo1234/p/15921356.html)[7.WebKit Inside: CSS 样式表的匹配时机2023-10-05](https://github.com/chaoguo1234/p/17743557.html):[楚门加速器官网](https://chuanggeye.com)[8.WebKit Insie: Active 样式表2023-10-07](https://github.com/chaoguo1234/p/17744843.html)[9.WebKit Inside: CSS 的匹配原理03-18](https://github.com/chaoguo1234/p/18778101)[10.WebKit Inside: px 与 pt03-23](https://github.com/chaoguo1234/p/18788098)[11.WebKit Inside: 渲染树03-30](https://github.com/chaoguo1234/p/18800600)[12.WebKit Inside: GPU 进程调试04-11](https://github.com/chaoguo1234/p/18819832)

13.WebKit Insie: WebKit 调试(二)09-20

收起

# 1 调试 WebKit 的方式

调试`WebKit`常见的方式是在`Apple`提供的`WebKit` `workspace`新建一个`Project`进行调试。

**这种方式最适合我们深入研究`WebKit`的源码**。

而在工作中，公司项目有时会遇到一些`WebKit`的问题，这种时候就有`2`种调试方式可以选择。

第`1`种方式，就是在我们新建于`WebKit` `workspace`里的`Project`进行调试。

但是，这种方式需要我们能构建出公司项目的环境，以便复现问题。

通常，构建公司项目环境并不是一个简单的过程。

第`2`种方式，就是直接将公司项目中使用的`WebKit`，替换成我们自己编译的，可以调试的`WebKit`。

**通过这种方式，可以避免构建公司项目环境的过程**。

# 2 公司项目中 WebKit 的调试

`1` 编译好`Apple`的`WebKit`源码。编译方法可以参见`WebKit`官网或者[《Xcode 编译 WebKit》](https://github.com "《Xcode 编译 WebKit》")。

`2`在公司项目的`Xcode`菜单中，选择`File` `->` `Project Settings...`。

![image](https://img2024.cnblogs.com/blog/489427/202509/489427-20250920170230811-774873864.png)

`3` 在弹出的对话框中，选择`Advanced...`。

![image]()

`4` 在弹出的对话框中，做如下配置:

![image]()

其中，`Products`和`Intermediates`中的路径，为第`1`步中，`WebKit`源码编译后产物所在目录。

做好这些设置之后，在公司项目里就可以调试`WebKit`源码了。

需要注意的是，如果公司项目是一个`workspace`，那么第`2`步中的菜单会是`File` `->` `workspace settings...`。

同时，此方法只能用在**模拟器**上。
