V2RayN是PC平台上一个对新手比较友好的V2Ray Windows客户端。写个简单的V2RayN使用教程帮助新手

备注
以下教程均以使用了本站的一键安装V2Ray脚本为替代：V2Ray一键安装脚本
如果你还没有安装V2Ray，可以参考这教程：V2Ray构建详细图文教程

下载V2RayN
备注：按住Ctrl +单击，即可在新窗口打开链接

下载链接： https : //github.com/2dust/v2rayN/releases/latest

然后选择v2rayN-Core.zip下载
下载好了之后，解压，然后打开解压的文件夹
目录大概如下图所示


获取V2Ray客户端配置
SSH登录你的VPS（如果你没登录）
输入v2ray url

然后复制vmess链接（将链接全选，然后鼠标快捷键，再选择复制即可）

配置V2RayN
双击v2rayN.exe启动，然后在任务栏托盘找到V2RayN图标并双击它
添加一个VMess服务器


从一级引入URL


设置本地监听端口，此处我将它设置为2333


启用系统代理
在任务栏托盘中找到V2RayN图标并单击鼠标右键，然后选择启动系统代理和
设置系统代理模式” PAC模式
之后在V2RayN主界面上，找到检查更新”检查更新PAC

测试一下
在完成上面的步骤的时候，正常而言，你已经处于翻转出去的状态了
OK，此时你已经自由了，赶紧打开 Google 找部十八减的大电影喵喵吧。哈哈

备注一，如果您浏览器有使用Proxy SwitchyOmega，请点击它的图标然后选择系统代理
备注二，如果您在使用Firefox浏览器，打开选项，找到网络代理，再选上使用系统代理

暂停一下
默认而言，使用V2RayN的启动系统代理来管理翻墙比较简捷一些，浏览器直接就能翻出去了
说着当然，如果你想要手动来管理浏览器的代理也行，往下看
备注，如果你不是有特别的需求，不需要参考下面的Firefox和Chrome的做法。

火狐浏览器
（什么？没有在使用Firefox，那赶紧来试用吧， Firefox Quantum，更好的浏览器。 ）
打开选项，找到网络代理

火狐设置代理
选择手动代理设置，输入127.0.0.1 和 2333，替换使用Socks v5代理DNS，然后确定即可。

设置代理信息
OK，此时你已经自由了，赶紧打开 Google 找部十八减的大电影喵喵吧。哈哈

Chrome（谷歌浏览器）
安装Proxy SwitchyOmega（如果您已经安装，知道怎么设置代理吧。。SOCKS5协议，2333范围）
在线安装：从Chrome应用商店安装

手动安装如下：
在Chrome地址栏输入chrome：// extensions打开扩展程序，然后
下载 代理SwitchyOmega ，打开链接后，找到SwitchyOmega_Chromium.crx下载，将下载完后的文件替换为刚才打开的扩展程序的标签进行安装
然后点击添加扩展程序即可

添加扩展程序
OK，在完成安装Proxy SwitchyOmega后，
浏览器会自动打开一个SwitchyOmega选项的窗口，选择跳过教程，

跳过教程
选择导入/导出，在线恢复，输入： https : //github.com/FelisCatus/SwitchyOmega/wiki/GFWList.bak

在线恢复
选择GFWed，设置代理端口为2333，然后点击应用选项

设置代理
然后右上角找到Proxy SwitchyOmega图标，点击它，再点击自动切换

切换代理
OK，此时你已经自由了，赶紧打开 Google 找部十八减的大电影喵喵吧。哈哈

结束
代理SwitchyOmega，直接使用V2RayN：启动系统代理就可以自动翻出了
如果你有使用代理SwitchyOmega
V2RayN ，代理SwitchyOmega那边也要设置成对应的端口就行
啊〜生活如此美好

