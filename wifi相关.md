# 二、撞库
## 安装macports

1）如果等在太久还卡住，那么直接干掉（option+command+esc打开强制退出应用程序窗口）

同时还要干掉一另一个系统的安装进程（ps aux | grep install可以找到，具体名字没记下来）

2）断网后再试试，我在这成功了，运气不好就重启试试吧。记得断网

3）修改/opt/local/etc/macports/sources.conf，把最后的rsync注释掉换成其它镜像源。
镜像在这https://trac.macports.org/wiki/Mirrors，或者sources.conf上面也有这个网址

4）运行sudo port selfupdate，如果失败再试试其它镜像吧，祝好运
原因在stackoverflow找到了，

https://stackoverflow.com/questions/32177436/macports-install-hangs-remains-unusable/32196559#32196559，

就是默认的那个源有问题（什么问题不清楚），所以最后一步卡在selfupdate那里，要结束掉换个能用的源再手动selfupdate。

## 三、安装Aircrack
安装好Macport后我们安装Aircrack，命令

sudo port install aircrack-ng

等待一段时间

安装好后我们尝试使用aircrack-ng命令，发现wireless-tools找不到，那么还有其他可以监听抓包的么？答案是有的，而且正是mac系统下自带的airport，首先我们将airport命令引入到用户命令里。

sudo ln -s /System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport /usr/sbin/airport

然后在终端内敲入

airport -s

Snip20131109_1-300x114

可以看到扫描到附近的wifi

然后开始监听，命令

sudo airport en0 sniff  1

输入管理员密码

值得注意的是，我的网卡地址是en0，如果你要查看你的网卡地址可以在关于本机，更多信息，系统报告内查看

Snip20131109_2-300x219

 

生成的cap文件在/tmp文件夹内，可以使用Finder前往文件夹输入/tmp

得到cap文件后我们就可以使用Aircrack来进行暴力破解了，这里提醒大家，使用一个好的字典是很重要的，我就吃过这样的亏，一个9位的纯数字字典大概1G多，结果经过几个小时的破解，密码是987654321另我很郁闷，所以我搞了一个常用的wifi密码字典。

字典文件我就不提供了，大家可以网上搜索，如果有需要可以留言。

下面我们使用Aircrack-ng命令来进行cap的破解，我将/tmp的cap文件复制到桌面（desktop）打开终端，输入：cd desktop

假设我们的字典文件为1.txt，cap文件为1.cap那么我输入命令

aircrack-ng -w 1.txt 1.cap

耐心等待会提示

Index number of target network ?

这时候你需要查看一下有没有获取到握手包

往上拉

Snip20131109_3-300x189

 

我们看到2获取到了一个握手包，那么我们在Index number of target network ? 后面输入2回车

开始破解

Snip20131109_4-300x189

 

破解成功后会提示密码

KEY FOUND! [   ]

Snip20131109_5-300x189