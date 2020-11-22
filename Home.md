代码下载： https://github.com/cleverchap/Flower.git

查看有同一局域网内有哪些IP arp -a

OSError: [Errno 48] Address already in use 解决办法：前者很简单，杀死进程．后者更简单把正在run的项目停掉． lsof -i :5000 # 这个命令针对我用的port 5000

如果是查看本机所有的进行的进程： ps aux　 #　用ps -A查看所有进程

杀死进程： kill -9 PID # PID是进程号,查看进程时会显示，比如23645

树莓派云灌溉系统的实现 https://github.com/sogeisetsu/shumeipai

在树莓派上读取土壤湿度传感器读数-python代码实现及常见问题（全面简单易懂） https://bbs.huaweicloud.com/blogs/178706

树莓派土壤湿度传感器 - 全文 http://www.elecfans.com/yuanqijian/sensor/20180122620414_a.html

自动浇灌系统： https://make.quwj.com/project/78

树莓派实现自动浇花程序 https://blog.csdn.net/jiaojuan9641/article/details/107510342

BME传感器引脚连接： http://www.waveshare.net/wiki/BME280_Environmental_Sensor

BME Python代码： https://www.jianshu.com/p/3eeac8b4123b?utm_campaign=hugo

查询温度湿度压强传感器是否在位： i2cdetect -y 1

树莓派4B 使用gpio readall无法查询到管脚信息的问题及解决办法 https://blog.csdn.net/SmartTiger_CSL/article/details/102859831

使用树莓派控制继电器 https://www.cnblogs.com/songxingzhu/p/7965925.html 一、使用方法总结： 　　VCC接+5v，GND接负，IN1接GPIO口， 二、然后使用Linux命令或者编程控制GPIO口高低电位即可，如：执行下列命令： 　　gpio readall 列出所有针角 　　gpio mode 1 out 设置[以writePi编号为1]的GPIO（即GPIO1口） 口为输出模式 　　gpio mode -g 18 out 设置[以BCM编号为18]的GPIO（即GPIO1口）口为输出模式 　　gpio read 1 获取当前GPIO1口的电平（0或1） 　　gpio write 1 0 设置当前GPIO1口的电平为0（低电平）

---

镜像安装下载：https://www.raspberrypi.org/downloads/

镜像下载：
https://www.raspberrypi.org/downloads/raspberry-pi-os/

解压缩软件：https://theunarchiver.com/

Etcher刷系统：https://www.balena.io/etcher/

树莓派实验室：https://shumeipai.nxez.com/hot-explorer#beginner

Sense HAT：https://pythonhosted.org/sense-hat/

Sense HAT github: https://github.com/astro-pi/python-sense-hat

树莓派接华为IOT平台：https://blog.csdn.net/m0_38022615/article/details/84552903

---
以下内容来自于树莓派实验室：

Raspbian 中国软件源
https://shumeipai.nxez.com/2013/08/31/raspbian-chinese-software-source.html

PUTTY登录：https://shumeipai.nxez.com/2013/09/07/using-putty-to-log-in-to-the-raspberry-pie.html

中文字体：https://shumeipai.nxez.com/2016/03/13/how-to-make-raspberry-pi-display-chinese.html

更改键盘布局：https://shumeipai.nxez.com/2017/11/13/raspberry-pi-change-the-keyboard-layout.html

SSH连接被拒绝：https://shumeipai.nxez.com/2017/02/27/raspbian-ssh-connection-refused.html

VNC Viewer 远程桌面配置教程：https://shumeipai.nxez.com/2018/08/31/raspberry-pi-vnc-viewer-configuration-tutorial.html

VNC Viewer 设置分辨率：
https://shumeipai.nxez.com/2019/07/08/set-the-resolution-of-the-raspberry-pi-vnc.html

无屏幕和键盘配置树莓派WiFi和SSH：
https://shumeipai.nxez.com/2017/09/13/raspberry-pi-network-configuration-before-boot.html

没有显示器且IP未知的情况下登录树莓派：
https://shumeipai.nxez.com/2013/09/07/no-screen-unknow-ip-login-pi.html

树莓派 Raspberry Pi 设置无线上网
https://shumeipai.nxez.com/2016/09/17/raspberry-pi-set-up-a-wireless-internet-access.html

树莓派安装中文输入法：
https://shumeipai.nxez.com/2015/03/11/raspberry-pi-to-install-chinese-input-method-fcitx-and-google-pinyin-ime.html

树莓派+温度传感器实现室内温度监控：
https://shumeipai.nxez.com/2013/10/03/raspberry-pi-temperature-sensor-monitors.html

